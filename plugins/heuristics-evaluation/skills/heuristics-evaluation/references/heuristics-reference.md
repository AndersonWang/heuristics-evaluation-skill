# Heuristics Reference — Good/Bad Examples

Concrete examples for each of Nielsen's 10 heuristics. Use these to ground findings when explaining violations to stakeholders, or to check your own observations.

---

## H1 — Visibility of System Status

The system should always keep users informed about what is going on through appropriate feedback within a reasonable time.

**Check for:** Loading indicators, progress bars, status messages after actions, real-time validation, clear indication of current state.

| Good | Bad |
|------|-----|
| Spinner during form submission | Page freezes with no feedback |
| "Step 3 of 5" progress indicator | Multi-step form with no progress |
| "Saved successfully" toast | Silent save with no confirmation |
| Email field turns green when valid | No indication until submit |
| Upload percentage shown | File upload with no progress |

---

## H2 — Match Between System and Real World

The system should speak the user's language — words, phrases, and concepts familiar to the user rather than system-oriented terms.

**Check for:** Plain language, familiar metaphors, logical information order, domain-appropriate terminology.

| Good | Bad |
|------|-----|
| "Save" button | "Persist to datastore" |
| Shopping cart icon | Abstract database icon |
| "Your order" | "Transaction #38291" |
| "Delete account" | "Terminate entity record" |
| Chronological event list | Reverse-sorted by internal ID |

---

## H3 — User Control and Freedom

Users often choose system functions by mistake and need a clearly marked "emergency exit" to leave the unwanted state without having to go through an extended dialogue.

**Check for:** Undo/redo, cancel buttons, easy back navigation, exit from modals, Esc key support.

| Good | Bad |
|------|-----|
| Undo after delete | Immediate permanent deletion |
| "Cancel" available in forms | Only "Submit" available |
| × to close modal | Click outside modal only |
| Back button works in checkout | Checkout flow disables browser back |
| "Restore" in trash folder | No recovery after deletion |

---

## H4 — Consistency and Standards

Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform conventions.

**Check for:** Consistent terminology, uniform visual design, standard interaction patterns, predictable layouts.

| Good | Bad |
|------|-----|
| All CTAs are filled buttons | Mix of filled/outlined for primary actions |
| "Save" always top-right | "Save" in different locations per screen |
| Gear icon = settings everywhere | Settings in nav bar on one page, footer on another |
| Same destructive action style (red) | Red used for both errors and accent color |
| Tab = move focus everywhere | Tab advances form on page 1, submits on page 2 |

---

## H5 — Error Prevention

Even better than good error messages is a careful design that prevents a problem from occurring in the first place.

**Check for:** Confirmation dialogs for destructive actions, input constraints, default safe options, clear disabled states, inline help.

| Good | Bad |
|------|-----|
| "Are you sure you want to delete?" | Immediate delete on single click |
| Date picker widget | Free-text date entry with ambiguous format |
| Grayed-out unavailable options | Error shown only after user selects and submits |
| Character counter on text fields | Error after exceeding character limit |
| Matching password field | No confirmation on password set |

---

## H6 — Recognition Over Recall

Minimize the user's memory load by making objects, actions, and options visible. Users should not have to remember information from one part of the interface to another.

**Check for:** Visible options/menus, recently used items, autocomplete, clear labels, contextual information.

| Good | Bad |
|------|-----|
| Dropdown showing all options | Must type exact value |
| "Recent searches" shown | Empty search box |
| Labels on form fields (not just placeholders) | Placeholder-only inputs (disappear on focus) |
| Breadcrumbs showing current location | No indication of where user is |
| Keyboard shortcut shown in tooltip | Shortcuts only in undiscoverable help doc |

---

## H7 — Flexibility and Efficiency of Use

Accelerators — unseen by the novice — may speed up the interaction for the expert. Allow users to tailor frequent actions.

**Check for:** Keyboard shortcuts, power-user features, batch operations, customization options.

| Good | Bad |
|------|-----|
| Cmd/Ctrl+S to save | Must click File → Save |
| Drag-and-drop as well as click-to-add | Drag-and-drop only |
| "Select all" checkbox | Must select items one at a time |
| Saved filter presets | Must re-apply filters each visit |
| Bulk actions on selected items | Must act on items individually |

---

## H8 — Aesthetic and Minimalist Design

Dialogues should not contain irrelevant or rarely needed information. Every extra unit of information competes with relevant information and diminishes its relative visibility.

**Check for:** Clean interface, progressive disclosure, essential information first, appropriate whitespace, clear visual hierarchy.

| Good | Bad |
|------|-----|
| Key info prominent, details on request | Wall of text on first screen |
| "Show advanced options" for power users | All settings visible at once |
| Clean 5-field form | 50-field form on one page |
| One primary CTA per screen | 4 equally weighted CTAs |
| Card content trimmed with "Read more" | Full article bodies in a list view |

---

## H9 — Help Users Recognize, Diagnose, and Recover from Errors

Error messages should be expressed in plain language, precisely indicate the problem, and constructively suggest a solution.

**Check for:** Plain language errors, specific problem identification, constructive solutions, error shown near the problem.

| Good | Bad |
|------|-----|
| "Email format invalid — example: name@example.com" | "Invalid input" |
| Error shown next to the field | All errors listed at top of page |
| "Try again or contact support if this continues" | Error code with no guidance |
| "Password must be at least 8 characters" | "Password too weak" |
| Inline correction suggestion | Modal error requiring page reload |

---

## H10 — Help and Documentation

Even though it is better if the system can be used without documentation, it may be necessary to provide help. Help should be easy to search, focused on the user's task, and list concrete steps.

**Check for:** Contextual help, searchable documentation, tooltips for complex features, onboarding for new users.

| Good | Bad |
|------|-----|
| Tooltip on hover for icon-only buttons | No explanation for unlabeled icons |
| Inline help text below form fields | Separate help document only |
| "What's this?" links near complex features | Users must figure it out themselves |
| Onboarding flow for first-time users | Blank state with no guidance |
| Search in help center | FAQ list requiring manual scanning |
