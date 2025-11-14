# Just Read Extension API Documentation

This reference covers the primary scripts that make up the Just Read browser extension. It documents the publicly callable functions, their responsibilities, their parameters and return values (when applicable), and how they cooperate to deliver the reader experience. The guide focuses on four entry points:

- `background.js` — event-driven background service worker.
- `content_script.js` — in-page overlay and reader experience.
- `options.js` — user-facing customization dashboard.
- `messager.js` — lightweight bridge between the website and the extension.

Each section groups related functionality, highlights dependencies across modules, and offers usage notes and examples to help you extend or integrate with the existing code.

---

## Background Script (`background.js`)

These functions orchestrate tab-level behavior and Chrome extension surface integrations (action button, keyboard shortcuts, context menus, and autorun logic).

### Utilities

- `isEmpty(obj)` — Shared helper that returns `true` when the provided object has no enumerable properties. Used before mutating autorun lists to avoid null/undefined pitfalls.

```1:6:background.js
function isEmpty(obj) {
  if (obj) return Object.keys(obj).length === 0;
  return true;
}
```

Usage example:
```js
if (!isEmpty(currentDomains)) {
  // Prevent duplicate autorun entries
}
```

### Action Entrypoints

- `startJustRead(tab?)`
  - Summary: Launches the reader experience in the active tab or the provided tab instance by delegating to `executeScripts`.
  - Parameters: `tab` (`chrome.tabs.Tab` | `undefined`) — if omitted, the function queries the active tab in the current window.
  - Returns: `void`
  - Side effects: Triggers content script injection, updates action badge, optionally queues autorun sync.
  - Usage example:
    ```js
    // Triggered whenever the extension icon is clicked.
    chrome.action.onClicked.addListener(startJustRead);
    ```

- `startSelectText()`
  - Summary: Enables “select text to read” mode before invoking `startJustRead`.
  - Returns: `void`
  - Side effects: Writes `useText: true` to `chrome.storage.sync`, then calls `startJustRead()` for the active tab.
  - Usage example:
    ```js
    // Keyboard command binding declared in manifest.json
    chrome.commands.onCommand.addListener((command) => {
      if (command === "select-text") startSelectText();
    });
    ```

```8:67:background.js
function startJustRead(tab) {
  if (tab) {
    executeScripts(tab.id);
  } else {
    chrome.tabs.query({ currentWindow: true, active: true }, (tabArray) => {
      if (tabArray.length) executeScripts(tabArray[0].id);
    });
  }
}

function startSelectText() {
  chrome.storage.sync.set({ useText: true });
  startJustRead();
}
```

### Script Injection

- `executeScripts(tabId)`
  - Summary: Injects third-party parsing libraries and the main content script into the target tab while guarding against duplicate executions.
  - Parameters: `tabId` (`number`) — target tab identifier.
  - Returns: `Promise<void>` (via implicit promise from `chrome.scripting.executeScript().then(...)`).
  - Side effects:
    - Uses a `preventInstance` map to avoid redundant injections per tab.
    - Sets the browser action badge to `on` during load.
    - Resets `useText` and `runOnLoad` flags after injection completes.
    - Conditionally enqueues autorun storage updates by calling `addSiteToAutorunList`.
  - Usage example:
    ```js
    // Safe re-use for custom keyboard shortcut execution flow
    chrome.commands.onCommand.addListener((command) => {
      if (command === "open-just-read") executeScripts(activeTabId);
    });
    ```

```18:61:background.js
function executeScripts(tabId) {
  if (preventInstance[tabId]) return;

  preventInstance[tabId] = true;
  setTimeout(() => delete preventInstance[tabId], 10000);

  chrome.action.setBadgeBackgroundColor({ color: [242, 38, 19, 230] });
  chrome.action.setBadgeText({ text: "on" });

  chrome.storage.sync.get("alwaysAddAR", function (result) {
    if (result && result["alwaysAddAR"]) {
      addSiteToAutorunList(null, tab);
    }
  });

  chrome.scripting
    .executeScript({
      target: { tabId: tabId, allFrames: false },
      files: [
        "/external-libraries/readability/readability.js",
        "/external-libraries/datGUI/dat.gui.min.js",
        "/external-libraries/DOMPurify/purify.min.js",
        "/external-libraries/Rangy/rangy.min.js",
        "/external-libraries/Rangy/rangy-classapplier.min.js",
        "/external-libraries/Rangy/rangy-highlighter.min.js",
        "/external-libraries/Rangy/rangy-textrange.min.js",
      ],
    })
    .then(() => {
      chrome.scripting.executeScript({
        target: { tabId: tabId, allFrames: false },
        files: ["content_script.js"],
      });

      setTimeout(function () {
        chrome.action.setBadgeText({ text: "" });
        chrome.storage.sync.set({ useText: false });
        chrome.storage.sync.set({ runOnLoad: false });
      }, 1000);
    });
}
```

### Context Menu Management

- `createPageCM()`, `createLinkCM()`, `createAutorunCM()`
  - Summary: Create context menu items used to open the current page, a link, or add the current site to the autorun list.
  - Returns: `void`
  - Side effects: Register context menu entries and persist menu ID handles.

- `updateCMs()`
  - Summary: Synchronizes context menu availability with the user’s stored preferences.
  - Parameters: none (reads `chrome.storage.sync` for `enable-*` keys).
  - Returns: `void`
  - Side effects: Conditionally creates or deletes menu entries; creates defaults when no preferences exist.
  - Usage example:
    ```js
    chrome.runtime.onMessage.addListener((request) => {
      if (request.updateCMs === "true") updateCMs();
    });
    ```

```68:184:background.js
function createPageCM() {
  pageCMId = chrome.contextMenus.create(
    {
      title: "View this page using Just Read",
      id: "pageCM",
      contexts: ["page"],
    },
    chrome.runtime.lastError
  );
}

function createLinkCM() {
  linkCMId = chrome.contextMenus.create(
    {
      title: "View the linked page using Just Read",
      id: "linkCM",
      contexts: ["link"],
    },
    chrome.runtime.lastError
  );
}

function createAutorunCM() {
  autorunCMId = chrome.contextMenus.create(
    {
      title: "Add this site to Just Read's auto-run list",
      id: "autorunCM",
      contexts: ["page"],
    },
    chrome.runtime.lastError
  );
}

function updateCMs() {
  chrome.storage.sync.get(
    ["enable-pageCM", "enable-linkCM", "enable-autorunCM"],
    function (result) {
      let size = 0;
      for (let key in result) {
        size++;
        // ... existing code ...
      }
      if (size === 0) {
        createPageCM();
        createLinkCM();
        createAutorunCM();
      }
    }
  );
}
```

### Autorun Management

- `addSiteToAutorunList(info?, tab)`
  - Summary: Adds the current site to the autorun allowlist used to automatically open Just Read on future visits.
  - Parameters:
    - `info` (`chrome.contextMenus.OnClickData` | `null`) — optional, supplies `pageUrl` when invoked from the context menu.
    - `tab` (`chrome.tabs.Tab`) — falls back to active tab when `info` is `null`.
  - Returns: `void`
  - Side effects:
    - Normalizes hostnames and paths into regex-friendly entries.
    - Writes updated arrays back into `chrome.storage.sync`.
    - Logs status messages via `console.log` / `console.error`.
  - Usage example:
    ```js
    chrome.contextMenus.onClicked.addListener((info, tab) => {
      if (info.menuItemId === "autorunCM") addSiteToAutorunList(info, tab);
    });
    ```

```101:138:background.js
function addSiteToAutorunList(info, tab) {
  chrome.storage.sync.get("auto-enable-site-list", function (result) {
    let url = new URL((info != null && info.pageUrl) || tab.url);
    let entry;
    if (url.pathname !== "/" && url.pathname !== "") {
      entry = url.hostname + "/.+";
    } else {
      entry = url.hostname;
    }
    let currentDomains = result["auto-enable-site-list"];
    if (!isEmpty(currentDomains)) {
      if (!currentDomains.includes(entry)) {
        chrome.storage.sync.set(
          {
            "auto-enable-site-list": [...currentDomains, entry],
          },
          function () {
            if (currentDomains.indexOf(url.hostname)) {
              console.log(
                "Just Read auto-run entry added.\n\nWarning: An auto-run entry with the same hostname has already been added. Be careful to not add two duplicates."
              );
            } else {
              console.log("Just Read auto-run entry added.");
            }
          }
        );
      } else {
        console.error(
          "Entry already exists inside of Just Read's auto-run list. Not adding new entry."
        );
      }
    } else {
      chrome.storage.sync.set({ "auto-enable-site-list": [entry] });
    }
  });
}
```

### Global Event Wiring

- Event subscriptions wire user actions and tab lifecycle events to the functions described above:
  - Action clicks → `startJustRead`.
  - Commands (keyboard shortcuts) → `startJustRead` / `startSelectText`.
  - Runtime messages → open options, refresh context menus, close tabs, reset autorun timers, sync premium secrets.
  - Context menu clicks → open/select/autorun flows.
  - Tab updates (`chrome.tabs.onUpdated`) → autorun detection and SR query parameter toggles.

```186:298:background.js
chrome.action.onClicked.addListener(startJustRead);
chrome.commands.onCommand.addListener(function (command) {
  if (command == "open-just-read") startJustRead();
  if (command == "select-text") startSelectText();
});
chrome.runtime.onMessage.addListener(function (request, sender, sendResponse) {
  if (request === "Open options") {
    chrome.runtime.openOptionsPage();
  } else if (request.updateCMs === "true") {
    updateCMs();
  } else if (request.closeTab === "true") {
    chrome.tabs.query(
      { active: true, lastFocusedWindow: true },
      function (tabs) {
        const tab = tabs[0];
        setTimeout(function () {
          chrome.tabs.remove(tab.id);
        }, 100);
      }
    );
  }
  // ... existing code ...
});
chrome.contextMenus.onClicked.addListener(function (info, tab) {
  if (info.menuItemId === "selectContentCM") {
    startSelectText();
  } else if (info.menuItemId === "pageCM") {
    startJustRead();
  } else if (info.menuItemId === "linkCM") {
    chrome.tabs.create({ url: info.linkUrl, active: false }, function (newTab) {
      chrome.storage.sync.set({ runOnLoad: true });
      startJustRead(newTab);
    });
  } else if (info.menuItemId === "autorunCM") {
    addSiteToAutorunList();
  }
});
chrome.tabs.onUpdated.addListener(function (tabId, changeInfo, tab) {
  if (preventInstance[tabId]) return;
  const change = Date.now() - lastClosed;
  if (changeInfo.status === "complete" && change > 300) {
    chrome.storage.sync.get("auto-enable-site-list", function (siteListObj) {
      // ... existing code ...
    });
  }
});
```

---

## Content Script (`content_script.js`)

The content script is responsible for transforming the current page into a distraction-free reader surface. Because the script is large, functions are grouped by feature area.

### Utility Helpers

- `isEmpty(obj)` — Returns `true` when the object has no own enumerable properties, guarding against `null` by treating it as empty. Example: `if (isEmpty(stylesheetObj)) { /* load defaults */ }`.
- `muteMe(elem)` / `mutePage()` — Mute a single media element or all audio/video tags on the host page. Typically invoked during `finishLoading` to silence background media.
- `uuidv4()` — Generates a RFC4122-style ID used for unique element identifiers (e.g., lightbox popovers).
- `stylesheetToString(s)` — Serializes a `CSSStyleSheet` to raw text for persistence.
- `convertCssVariableToReadableValue(color)` — Resolves CSS variable references to computed RGB values within the Just Read iframe.

```57:98:content_script.js
function isEmpty(obj) {
  return Object.keys(obj).length === 0;
}
function muteMe(elem) {
  elem.muted = true;
  elem.pause();
}
function mutePage() {
  document.querySelectorAll("video").forEach((video) => muteMe(video));
  document.querySelectorAll("audio").forEach((audio) => muteMe(audio));
}
function uuidv4() {
  return ([1e7] + -1e3 + -4e3 + -8e3 + -1e11).replace(/[018]/g, (c) =>
    (
      c ^
      (crypto.getRandomValues(new Uint8Array(1))[0] & (15 >> (c / 4)))
    ).toString(16)
  );
}
function stylesheetToString(s) {
  let text = "";
  Array.from(s.cssRules).forEach((rule) => (text += rule.cssText));
  return text;
}
function convertCssVariableToReadableValue(color) {
  if (color.toLowerCase().indexOf("var(") !== -1) {
    const regExp = /\(([^)]+)\)/;
    const cssVar = regExp.exec(color)[1];
    const computedStyles = getComputedStyle(
      document.getElementById("simple-article").contentWindow.document.body
    );
    return computedStyles.getPropertyValue(cssVar);
  }
  return color;
}
```

### Selection and Undo Stack

- `startSelectElement(doc)` — Presents a hover overlay that lets users pick a DOM subtree to render in Just Read. Listens for `pointerover`, `click`, and `keydown` events and highlights the current candidate.
- `startDeleteElement(doc)` — Enables in-reader element deletion mode, protecting UI controls and wiring undo support.
- `actionWithStack(actionName, elem)` / `popStack()` — Record reversible actions (`delete`, `edit`) and replay them to undo user changes.

Usage example:
```js
// Activate selection mode when the user triggers the "select text" option
if (useText) startSelectElement(document);

// Inside deletion mode, record removals
actionWithStack("delete", userSelectedElement);
```

```106:322:content_script.js
function startSelectElement(doc) {
  // ... existing code ...
  doc.addEventListener("pointerover", pointerFunc);
  doc.addEventListener("click", clickFunc);
  doc.addEventListener("keydown", escFunc);
  // ... existing code ...
}
function startDeleteElement(doc) {
  const pointerFunc = function (e) {
    const elem = e.target;
    // ... existing code ...
  };
  // ... existing code ...
}
const stack = [];
function actionWithStack(actionName, elem) {
  hasSavedLink = false;
  shareDropdown.classList.remove("active");
  // ... existing code ...
  stack.push(actionObj);
  undoBtn.classList.add("shown");
  getMeasurements();
}
function popStack() {
  let actionObj = stack.pop();
  if (actionObj && actionObj.type === "delete") {
    actionObj.parent.insertBefore(
      actionObj.elem,
      actionObj.parent.children[actionObj.index]
    );
  }
  if (stack.length === 0) {
    undoBtn.classList.remove("shown");
  }
  getMeasurements();
}
```

### Stylesheet Persistence Helpers

- `getStylesFromStorage(storage)` — Iterates through synced storage to populate local `stylesheetObj` entries (keys prefixed with `jr-`). Invoke during initialization to ensure user themes load.
- `setStylesOfStorage()` — Persists local theme changes back to `chrome.storage.sync`. Called after modifications to ensure cross-device syncing.

```329:345:content_script.js
function getStylesFromStorage(storage) {
  for (let key in storage) {
    if (key.substring(0, 3) === "jr-") {
      stylesheetObj[key.substring(3)] = storage[key];
    }
  }
}
function setStylesOfStorage() {
  for (let stylesheet in stylesheetObj) {
    const obj = {};
    obj["jr-" + stylesheet] = stylesheetObj[stylesheet];
    chrome.storage.sync.set(obj);
  }
}
```

Usage example:
```js
// During premium/authentication flow
getStylesFromStorage(chromeStorage);
setStylesOfStorage();
```

### Metadata Extraction & Content Selection

- `isRTL(s)` — Tests whether a string should be rendered right-to-left based on Unicode ranges, used to add `rtl` class to the container.
- `checkElemForDate(elem, attrList, deleteMe)` — Extracts date strings from DOM nodes, optionally flagging nodes for removal once the overlay is rendered.
- `getJSONSchema(text)` — Safe JSON parsing helper for `<script type="application/ld+json">` blocks.
- `getArticleDate()` — Aggregates date metadata via selectors, schema, and heuristics; returns fallback `Unknown date` when not found.
- `getArticleTitle()` — Prefers custom selectors, then `<title>` parsing with punctuation heuristics.
- `getArticleAuthor()` — Similar multi-strategy lookup for author attribution.
- `getArticleContainer()` — Chooses the best content root via selectors, schema, or heuristic expansion of paragraph-heavy nodes.

```352:758:content_script.js
function isRTL(s) {
  const ltrChars =
      "A-Za-z\u00C0-\u00D6\u00D8-\u00F6\u00F8-\u02B8\u0300-\u0590\u0800-\u1FFF" +
      "\u2C00-\uFB1C\uFDFE-\uFE6F\uFEFD-\uFFFF",
    rtlChars = "\u0591-\u07FF\uFB1D-\uFDFD\uFE70-\uFEFC",
    rtlDirCheck = new RegExp("^[^" + ltrChars + "]*[" + rtlChars + "]");
  return rtlDirCheck.test(s);
}
function checkElemForDate(elem, attrList, deleteMe) {
  // ... existing code ...
}
function getJSONSchema(text) {
  try {
    return JSON.parse(text);
  } catch (e) {
    console.error("Invalid JSON schema");
    return null;
  }
}
function getArticleDate() {
  // ... existing code ...
}
function getArticleTitle() {
  // ... existing code ...
}
function getArticleAuthor() {
  // ... existing code ...
}
function getArticleContainer() {
  // ... existing code ...
}
```

Usage tips:
- Pair `getArticleContainer()` with DOMPurify sanitization before injecting into the iframe (already handled by `createSimplifiedOverlay`).
- When adding new domain-specific selectors, populate `titleSelector`, `authorSelector`, and `contentSelector` so these functions can shortcut heuristics.

### Overlay Lifecycle Utilities

- `closeOverlay()` — Tears down the iframe overlay, restores scroll, clears timers, and notifies the background script. Also resets state caches like `simpleArticleIframe`.
- `linkListener(e)` — Handles in-overlay link navigation, ensuring same-page anchors scroll inside the iframe while external links navigate the top window.
- `checkAgainstBlacklist(elem, level)` — Guards against selecting comment widgets or other excluded elements during heuristic scans.
- `isContentElem(elem)` — Tests whether a node resides inside the main article container.

```760:894:content_script.js
function closeOverlay() {
  // ... existing code ...
}
function linkListener(e) {
  // ... existing code ...
}
const blacklist = ["comment"];
function checkAgainstBlacklist(elem, level) {
  // ... existing code ...
}
function isContentElem(elem) {
  if (
    simpleArticleIframe
      .querySelector(".simple-article-container")
      .contains(elem)
  )
    return true;
  else return false;
}
```

Usage example:
```js
// Allow ESC to exit the overlay safely
simpleArticleIframe.onkeydown = (event) => {
  if (event.key === "Escape") closeOverlay();
};
```

### Premium & Theme Bootstrapping

- `checkPremium()` — Determines whether the user is Premium by calling the Just Read backend as needed; throttled to once per day.
- `afterPremium()` — Loads or updates theme stylesheets, ensuring defaults are seeded and versioned.
- `addStylesheet(doc, link, classN)` — Injects CSS from extension resources into either the page or the iframe head.

```899:1073:content_script.js
function checkPremium() {
  // ... existing code ...
}
function afterPremium() {
  // ... existing code ...
}
function addStylesheet(doc, link, classN) {
  const xhr = new XMLHttpRequest();
  xhr.overrideMimeType("text/css");
  xhr.open("GET", chrome.runtime.getURL(link), true);
  xhr.onreadystatechange = function () {
    if (xhr.readyState == XMLHttpRequest.DONE && xhr.status == 200) {
      const style = doc.createElement("style");
      style.className = classN;
      style.innerHTML = xhr.responseText;
      doc.head.appendChild(style);
    }
  };
  xhr.send();
}
```

Usage example:
```js
// During launch sequence
checkPremium(); // will call afterPremium, load styles, then continueLoading
```

### UI Builders & Controls

- `addArticleMeta()` — Constructs the header block (title, author, publication date, reading time).
- `addCloseButton()`, `addPrintButton()`, `addDelModeButton()` — Generate UI controls for closing the overlay, printing, and toggling deletion mode.
- `addShareButton()` — Provides sharing dropdown and copy-to-clipboard functionality.
- `addSummarizeButton()` / `handleSummarizeClick(modelToTryWith?)` — Render and drive the OpenAI-powered summarizer, including retry logic for larger models.
- `addUndoButton()` — Returns the undo button element tied to stack operations.
- `addExtInfo()` — Adds the “Viewed using Just Read” footer snippet.
- Notification helpers: `addSummaryNotifier()`, `addPremiumNotifier()`, `addReviewNotifier()`, and `createNotification(options)` — Display contextual tooltips for upsell, reviews, and summarizer info.

```1013:1527:content_script.js
function addArticleMeta() {
  // ... existing code ...
}
function addCloseButton() {
  // ... existing code ...
}
function addPrintButton() {
  // ... existing code ...
}
function addDelModeButton() {
  // ... existing code ...
}
function addShareButton() {
  // ... existing code ...
}
function handleSummarizeClick(modelToTryWith) {
  // ... existing code ...
}
function addSummarizeButton() {
  // ... existing code ...
}
function addUndoButton() {
  // ... existing code ...
}
function addExtInfo() {
  // ... existing code ...
}
function addSummaryNotifier() {
  // ... existing code ...
}
function addPremiumNotifier() {
  // ... existing code ...
}
function addReviewNotifier(roundedNumViews, advertisePremium, tenK) {
  // ... existing code ...
}
function createNotification(options) {
  // ... existing code ...
}
```

Summarizer usage example:
```js
// Attach summarizer click handler after rendering controls
const summarizeBtn = addSummarizeButton();
summarizeBtn.addEventListener("click", () => handleSummarizeClick());
```

### Style Editor & GUI

- `addGUI()` — Builds the dat.GUI-based floating editor inside the reader, combining color pickers, typography sliders, and toggles.
- `updateEditorStyles(editor)` — Syncs GUI selections into the previewed iframe styles.
- `openFullStyles()` — Opens the full stylesheet editor modal.
- `checkFileName(fileName)` (content script variant) — Prevents duplicate theme names when saving custom styles.
- `updatePrevStyles(theme)` / `saveStyles()` / `closeStyleEditor()` / `openStyleEditor()` — Manage the inline CSS editor lifecycle, persistence, and cleanup.
- `getStylesheetValue(stylesheet, selector, property)` / `changeStylesheetRule(...)` — Low-level helpers to read or mutate specific CSS rules.

```1580:1888:content_script.js
function addGUI() {
  // ... existing code ...
}
function updateEditorStyles(editor) {
  // ... existing code ...
}
function openFullStyles() {
  // ... existing code ...
}
function checkFileName(fileName) {
  // ... existing code ...
}
function updatePrevStyles(theme) {
  // ... existing code ...
}
function saveStyles() {
  // ... existing code ...
}
function closeStyleEditor() {
  // ... existing code ...
}
function openStyleEditor() {
  // ... existing code ...
}
function getStylesheetValue(stylesheet, selector, property) {
  // ... existing code ...
}
function changeStylesheetRule(stylesheet, selector, property, value) {
  // ... existing code ...
}
```

Usage example:
```js
// Inject the GUI next to deletion button once iframe loads
uiContainer.insertBefore(addGUI(), delModeBtn);
```

### Highlighter & Inline Editing

- `initHighlighter()` — Configures Rangy class appliers and toolbar controls for highlighting.
- `handleEnd(e)` / `hidePickers()` / `hideToolbar()` / `checkBreakpoints()` — Event handlers for pointer interactions, responsive toolbar layout, and cleanup.
- `addHighlighterNotification()` — Announces the highlighter feature on first use.
- Text formatting helpers: `highlightSelectedText`, `colorSelectedText`, `bolden`, `italicize`, `underline`, `strikeThrough`, `toggleContentEditing`, `deleteSelection`, `removeHighlightFromSelectedText`.
- `createEditBar()` — Builds the floating formatting toolbar.

```1902:2333:content_script.js
function initHighlighter() {
  // ... existing code ...
}
function handleEnd(e) {
  // ... existing code ...
}
function hidePickers() {
  // ... existing code ...
}
function hideToolbar() {
  // ... existing code ...
}
function checkBreakpoints() {
  // ... existing code ...
}
function addHighlighterNotification() {
  // ... existing code ...
}
function highlightSelectedText(colorName) {
  // ... existing code ...
}
function colorSelectedText(colorName) {
  // ... existing code ...
}
function bolden() {
  document.execCommand("bold");
}
function italicize() {
  document.execCommand("italic");
}
function underline() {
  document.execCommand("underline");
}
function strikeThrough() {
  document.execCommand("strikeThrough");
}
function toggleContentEditing() {
  // ... existing code ...
}
function deleteSelection() {
  document.execCommand("delete");
}
function removeHighlightFromSelectedText() {
  // ... existing code ...
}
function createEditBar() {
  // ... existing code ...
}
```

Usage example:
```js
// Enable highlight toolbar after iframe loads
initHighlighter();
simpleArticleIframe.addEventListener("pointerup", handleEnd);
```

### Commenting System

- `addComment(loc)` — Creates a new comment block attached to an anchor point.
- `textChange()` / `placeComment()` — Manage comment text input and insertion relative to selection.
- `cancelComment(e, el)` — Removes pending or existing comments, cleaning associated anchors.
- `handlePointerMove(e)` — Tracks pointer to update comment placement instructions.
- `addInlineCommentFunctionality()` — Coordinates event handlers for inline comments and compact comment sidebar.
- Internal helpers: `findClosestPToClick`, `checkNearbyPosForP`, `insertComment({ el, place_before })`, `checkForAnchor`.

```2428:2769:content_script.js
function addComment(loc) {
  // ... existing code ...
}
function textChange() {
  // ... existing code ...
}
function placeComment() {
  // ... existing code ...
}
function cancelComment(e, el) {
  // ... existing code ...
}
function handlePointerMove(e) {
  // ... existing code ...
}
function addInlineCommentFunctionality() {
  // ... existing code ...
}
function findClosestPToClick(e) {
  // ... existing code ...
}
function checkNearbyPosForP(x, y, shift, num_tries) {
  // ... existing code ...
}
function insertComment({ el, place_before }) {
  // ... existing code ...
}
function checkForAnchor(el, i) {
  // ... existing code ...
}
```

Usage example:
```js
// Wire comment button in the iframe toolbar
addCommentBtn.onclick = () => addComment();
```

### Search & Autoscroll

- `scheduleSearch()` / `cancelSearch()` / `doSearch()` — Debounce and execute in-reader find-as-you-type functionality.
- `scrollPage()` — Implements smooth auto-scroll using `requestAnimationFrame`.
- `toggleScroll()` / `getPauseScrollBtn()` / `handleScrollSpeedInput(e)` / `getScrollSpeedInput()` — Controls to pause/resume auto-scroll and adjust speed.
- `getDocHeight()` — Computes combined document height for progress calculations.

```2761:2915:content_script.js
function scheduleSearch() {
  window.clearTimeout(timer);
  timer = window.setTimeout(doSearch, 100);
}
function cancelSearch() {
  window.clearTimeout(timer);
}
function doSearch() {
  // ... existing code ...
}
function scrollPage() {
  // ... existing code ...
}
function toggleScroll() {
  // ... existing code ...
}
function getPauseScrollBtn() {
  // ... existing code ...
}
function handleScrollSpeedInput(e) {
  // ... existing code ...
}
function getScrollSpeedInput() {
  // ... existing code ...
}
function getDocHeight() {
  // ... existing code ...
}
```

Usage example:
```js
// Kick off auto-scroll when preference enabled
if (chromeStorage["autoscroll"]) {
  lastTime = Date.now();
  scrollPage();
}
```

### Scrollbar & Progress Tracking

- `getMeasurements()` — Recalculates scroll metrics for the custom progress bar.
- `requestTick()` — Throttles measurement recalculations.
- `updateProgressBar()` — Updates scrollbar position based on scroll progress.
- `initScrollbar()` — Injects and wires the custom scrollbar UI into the iframe.

```2917:2993:content_script.js
function getMeasurements() {
  // ... existing code ...
}
function requestTick() {
  // ... existing code ...
}
function updateProgressBar() {
  // ... existing code ...
}
function initScrollbar() {
  // ... existing code ...
}
```

Usage example:
```js
if (chromeStorage["scrollbar"]) {
  initScrollbar();
}
```

### Sharing & Export

- `getContentFromJrView(keepJR)` — Serializes the iframe’s HTML, optionally stripping Just Read classes.
- `getSavableLink()` — Creates or restores a shareable version of the current article, managing comment persistence and copy-to-clipboard behavior.

```2976:3181:content_script.js
function getContentFromJrView(keepJR) {
  // ... existing code ...
}
function getSavableLink() {
  // ... existing code ...
}
```

Usage example:
```js
shareDropdown
  .querySelector(".simple-copy-link")
  .addEventListener("click", getSavableLink);
```

### Domain-Specific Overrides & Overlay Construction

- `getDomainSelectors()` — Loads domain-specific selectors from synced storage and populates globals used by metadata extraction.
- `createSimplifiedOverlay()` — Builds the iframe, transfer sanitized content, attach UI controls, comments, and event listeners.
- Internal helper `doStuff()` — Executes once the iframe document is ready (special-case delay for Firefox) to finalize setup.

```3182:3795:content_script.js
function getDomainSelectors() {
  // ... existing code ...
}
function createSimplifiedOverlay() {
  // ... existing code ...
  function doStuff() {
    // ... existing code ...
  }
  if (navigator.userAgent.toLowerCase().indexOf("firefox") > -1) {
    setTimeout(doStuff, 100);
  } else {
    doStuff();
  }
}
```

Usage example:
```js
// After loading styles and storage
getDomainSelectors(); // ends by calling createSimplifiedOverlay()
```

### Loading Lifecycle

- `continueLoading()` — Determines active theme, increments usage counters, and triggers overlay construction.
- `fadeIn()` — Handles fade transition and optional removal of original page content.
- `onSimpleArticleIframeLoaded(cb)` — Utility to defer callbacks until the iframe reaches `"complete"`.
- `finishLoading()` — Finalizes setup: injects required styles, wires link behavior, attaches auto-scroll, scrollbar, and mutes original page media.
- `launch()` — Entry point invoked after Chrome storage bootstrap; either starts selection mode or runs the full loading pipeline.

```3798:3969:content_script.js
function continueLoading() {
  // ... existing code ...
}
function fadeIn() {
  // ... existing code ...
}
function onSimpleArticleIframeLoaded(cb) {
  if (simpleArticleIframe.readyState === "complete") {
    cb();
    return;
  }
  simpleArticleIframe.defaultView.addEventListener("load", cb);
}
function finishLoading() {
  // ... existing code ...
}
function launch() {
  // ... existing code ...
}
```

Usage example:
```js
// Initial bootstrap after reading chrome storage
launch();
```

---

## Options Page (`options.js`)

The options page hosts the CSS editor, domain preferences, and premium-only toggles. Functions are grouped according to their role in preparing data, managing themes, and responding to user interactions.

### Core Helpers & Storage Sync

- `isEmpty(obj)` — Simple object emptiness check reused across theme-loading logic.
- `setDomains(domains)` — Converts the autorun domain array into newline-delimited text for the textarea.
- `getDataFromStorage(storage)` — Processes every key returned from `chrome.storage.sync.get`, initializing form controls, style objects, and premium flags.
- `setStylesOfStorage(nextFunc?)` — Persists `stylesheetObj` entries back to sync storage, optionally executing a callback after each save.
- `removeStyleFromStorage(stylesheet)` — Removes a persisted stylesheet entry when the user deletes a theme.

```55:150:options.js
function isEmpty(obj) {
  return Object.keys(obj).length === 0;
}
function setDomains(domains) {
  let domainString = "";
  for (let i = 0; i < domains.length; i++) {
    domainString += domains[i] + "\n";
  }
  domainList.value = domainString;
}
function getDataFromStorage(storage) {
  for (let key in storage) {
    if (key === "auto-enable-site-list") {
      setDomains(storage[key]);
    } else if (key === "hideSegments") {
      hideSegments.checked = storage[key];
    }
    // ... existing code ...
  }
}
function setStylesOfStorage(nextFunc) {
  for (let stylesheet in stylesheetObj) {
    const obj = {};
    obj["jr-" + stylesheet] = stylesheetObj[stylesheet];
    chrome.storage.sync.set(obj, function () {
      if (
        chrome.runtime.lastError &&
        chrome.runtime.lastError.message ===
          "QUOTA_BYTES_PER_ITEM quota exceeded"
      ) {
        chrome.runtime
          .getBackgroundPage()
          .alert(
            "File did not save: Your stylesheet is too big. Minifying it or removing lesser-used entries may help.\n\nYou can minify it at: https://cssminifier.com/"
          );
      } else {
        if (nextFunc) nextFunc();
      }
    });
  }
}
function removeStyleFromStorage(stylesheet) {
  chrome.storage.sync.remove(stylesheet);
}
```

Usage example:
```js
chrome.storage.sync.get(null, (result) => {
  getDataFromStorage(result);
  setStylesOfStorage(); // persists defaults if needed
});
```

### Theme Management & UI Actions

- `makeDoubleClick(doubleClickCallback, singleClickCallback)` — Utility to disambiguate single vs. double clicks on the stylesheet list.
- `checkFileName(fileName)` — Normalizes new theme names and prevents duplicates by appending numeric suffixes.
- `rename()` — Enables inline renaming for list items, ensuring storage stays in sync.
- `confirmChange()` — Prompts users before switching files if unsaved edits exist.
- `styleListOnClick()` — Loads the selected stylesheet into the Ace editor and updates active indicators.

```152:272:options.js
function makeDoubleClick(doubleClickCallback, singleClickCallback) {
  return (function () {
    let clicks = 0,
      timeout;
    return function () {
      const me = this;
      clicks++;
      if (clicks == 1) {
        singleClickCallback && singleClickCallback.apply(me, arguments);
        timeout = setTimeout(function () {
          clicks = 0;
        }, 400);
      } else {
        timeout && clearTimeout(timeout);
        doubleClickCallback && doubleClickCallback.apply(me, arguments);
        clicks = 0;
      }
    };
  })();
}
function checkFileName(fileName) {
  let tempName = fileName,
    count = 1;
  while (stylesheetObj[tempName])
    tempName = fileName.replace(/(\.[\w\d_-]+)$/i, "(" + count++ + ").css");
  return tempName;
}
function rename() {
  // ... existing code ...
}
function confirmChange() {
  if (changed)
    if (
      chrome.runtime
        .getBackgroundPage()
        .confirm("Do you really want to change files before saving?")
    )
      return false;
    else return true;
  else return false;
}
function styleListOnClick() {
  // ... existing code ...
}
```

Usage example:
```js
stylesheetListItems.forEach((item) => {
  item.onclick = makeDoubleClick(rename, styleListOnClick);
});
```

### Loading & Premium Checks

- `continueLoading()` — Ensures dark theme exists, verifies premium status via API (when secret present), then calls `finishLoading()`.
- `finishLoading()` — Populates the stylesheet list UI, attaches event listeners, and enables premium-only controls when applicable.
- `allowPremiumStuff()` — Unlocks premium UI affordances by toggling CSS classes.
- `getStylesheets()` — Entry point that pulls all synced data, seeds defaults if needed, then hands off to `continueLoading()`.

```274:421:options.js
function continueLoading() {
  if (typeof stylesheetObj[darkStylesheet] === "undefined") {
    // ... existing code ...
  }
  if (
    jrSecret &&
    (typeof jrLastChecked === "undefined" ||
      Date.now() - jrLastChecked > 86400000)
  ) {
    chrome.storage.sync.set({ jrLastChecked: Date.now() });
    fetch(jrDomain + "checkPremium", {
      mode: "cors",
      method: "POST",
      headers: { "Content-type": "application/json; charset=UTF-8" },
      body: JSON.stringify({ jrSecret: jrSecret }),
    })
      .then(function (response) {
        if (!response.ok) throw response;
        else return response.text();
      })
      .then((response) => {
        isPremium = response === "true";
        chrome.storage.sync.set({ isPremium: isPremium });
        finishLoading();
      })
      .catch((err) => console.error(`Fetch Error =\n`, err));
  } else {
    finishLoading();
  }
}
function finishLoading() {
  // ... existing code ...
  if (isPremium) {
    allowPremiumStuff();
  }
  addEventListeners();
}
function allowPremiumStuff() {
  document.querySelector(".options-subtitle").style.display = "block";
  document.querySelector(".upgrade").style.display = "none";
  document
    .querySelectorAll(".disabled")
    .forEach((el) => el.classList.remove("disabled"));
}
function getStylesheets() {
  chrome.storage.sync.get(null, function (result) {
    getDataFromStorage(result);
    if (isEmpty(stylesheetObj)) {
      const xhr = new XMLHttpRequest();
      xhr.overrideMimeType("text/css");
      xhr.open("GET", chrome.runtime.getURL(defaultStylesheet), true);
      xhr.onreadystatechange = function () {
        if (xhr.readyState == XMLHttpRequest.DONE && xhr.status == 200) {
          stylesheetObj[defaultStylesheet] = xhr.responseText;
          setStylesOfStorage();
          continueLoading();
        }
      };
      xhr.send();
      return;
    } else {
      continueLoading();
    }
  });
}
```

Usage example:
```js
document.addEventListener("DOMContentLoaded", getStylesheets);
```

### Saving & Applying Themes

- `continueSaving()` — Handles post-save UX updates, including adding new unlocked themes and animating the save button.
- `saveTheme()` — Writes the current editor contents to `stylesheetObj` and persists via `setStylesOfStorage`.
- `useTheme()` — Marks the selected theme as active, stores it in sync storage, and triggers the UI animation.
- `addEventListeners()` — Registers all UI handlers: domain list updates, premium toggles, new theme creation, deletion, etc.

```422:716:options.js
function continueSaving() {
  const currFileElem = document.querySelector(".stylesheets .active");
  if (currFileElem.classList.contains("locked")) {
    // ... existing code ...
  }
  saveButton.classList.add("saved");
  changed = false;
}
function saveTheme() {
  const currFileElem = document.querySelector(".stylesheets .active");
  if (!currFileElem.classList.contains("locked")) {
    stylesheetObj[currFileElem.innerText] = editor.getValue();
  }
  setStylesOfStorage(continueSaving);
}
function useTheme() {
  const themeToUse = document.querySelector(".stylesheets .active"),
    previouslyUsed = document.querySelector(".stylesheets .used");
  if (!themeToUse.classList.contains("locked")) saveTheme();
  if (previouslyUsed !== null) previouslyUsed.classList.remove("used");
  themeToUse.classList.add("used");
  const sheet = themeToUse.innerText;
  chrome.storage.sync.set({ currentTheme: sheet });
  useButton.classList.add("used");
  // ... existing code ...
}
function addEventListeners() {
  domainList.onkeyup = function (e) {
    const domainLine = domainList.value.split("\n").filter(String);
    chrome.storage.sync.set({ "auto-enable-site-list": domainLine });
  };
  summarizerOptions.onkeyup = function (e) {
    chrome.storage.sync.set({ "summarizer-options": summarizerOptions.value });
  };
  // ... existing code ...
}
```

Usage example:
```js
saveButton.onclick = saveTheme;
useButton.onclick = useTheme;
addEventListeners();
```

### Notifications

- `createNotification(options)` — Shared UI builder for inline notifications (premium upsell, etc.).
- `showPremiumNotification()` — Generates a premium upsell prompt using `createNotification`.

```742:796:options.js
function createNotification(options) {
  const oldNotification = document.querySelector(".jr-notifier");
  if (oldNotification)
    oldNotification.parentElement.removeChild(oldNotification);
  const notifier = document.createElement("div");
  notifier.className = "jr-tooltip jr-notifier";
  // ... existing code ...
  document.body.appendChild(notifier);
}
function showPremiumNotification() {
  const notification = {
    textContent:
      "To access this feature, upgrade to <a href='https://justread.link/#get-Just-Read' target='_blank'>Just Read Premium</a>!",
    url: "https://justread.link/#get-Just-Read",
    primaryText: "Learn more",
    secondaryText: "Maybe later",
  };
  createNotification(notification);
}
```

Usage example:
```js
if (!isPremium) {
  showPremiumNotification();
}
```

---

## Web Messaging Bridge (`messager.js`)

This script runs on Just Read web pages to exchange premium credentials with the extension.

- On load, it posts `{ hasJR: true }` to the Just Read origin, letting the website detect installed extensions.
- It listens for `message` events from `https://justread.link`, forwarding `jrSecret` and `resetJRLastChecked` payloads to the background script for storage updates.

```1:19:messager.js
const url = "https://justread.link";
window.postMessage({ hasJR: true }, url);
window.addEventListener(
  "message",
  (event) => {
    if (event.origin !== url) return;
    const jrSecret = event.data.jrSecret;
    const resetJRLastChecked = event.data.resetJRLastChecked;
    if (jrSecret) {
      chrome.runtime.sendMessage({ jrSecret });
    }
    if (resetJRLastChecked) {
      chrome.runtime.sendMessage({ resetJRLastChecked: true });
    }
  },
  false
);
```

Usage example:
```js
// No additional wiring required; script is injected from manifest "web_accessible_resources".
```

---

## Working With the Documentation

- To add new UI controls, follow the patterns in the content script sections: create a helper builder, register events inside `doStuff()`, and update undo/highlighter systems if necessary.
- When introducing new storage keys, update both `getDataFromStorage()` (options page) and `chrome.storage.sync.get(null, ...)` consumers in the content script to keep behavior in sync.
- For premium-gated features, rely on `isPremium` flags already set by `checkPremium()` and `continueLoading()` across scripts.


