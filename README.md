# Pantry Rescue

Pantry Rescue is a browser-based inventory and meal-planning app for households that want to use food before it goes to waste. It helps home cooks see what they already have, decide what to cook next, and buy only the ingredients they’re missing.

- **Pantry inventory** lets you add, edit, use, or discard ingredients. Each entry records a category, quantity, expiration date, and estimated value in USD.
- **Expiration alerts** surface ingredients due today through the next three days and flag items already past date.
- **Recipe recommendations** rank four recipes by the share of ingredients you have. Ingredients due soon break ties. Each recipe shows its preparation steps and what’s missing.
- **Shopping list** accepts missing recipe ingredients and manual entries. Check off items as you shop or remove them when you’re done.
- **Estimated savings** increases by the entered value when you mark a whole pantry entry as used. Discarded entries add nothing.

## Run locally

1. Open a terminal at the repository root. If you are using VS Code’s Dev Containers extension, open the repository in the supplied dev container.
2. Start the app from your laptop terminal:

   ```bash
   python3 -m http.server 8000 --bind 127.0.0.1 --directory project
   ```

   From inside a dev container, use the command below, then forward port `8000` in VS Code’s **Ports** panel if it has not been forwarded automatically.

   ```bash
   python3 -m http.server 8000 --bind 0.0.0.0 --directory project
   ```

3. Open [http://localhost:8000/](http://localhost:8000/). Keep the terminal open while using the app. Press **Ctrl+C** to stop the server.

Running the app requires Python 3 and a modern browser. Node.js 20 or newer runs the unit tests. The application uses plain HTML, CSS, and JavaScript modules, with bundled photos and no build step or API keys.

## Screenshots

Both screenshots show the sample household inventory.

| Desktop overview | Mobile overview |
| --- | --- |
| ![Pantry Rescue desktop overview with sidebar, pantry statistics, expiration priorities, and a recipe](docs/pantry-rescue-dashboard.png) | ![Pantry Rescue mobile overview with top navigation and stacked dashboard panels](docs/pantry-rescue-mobile.png) |

## Data and estimates

The first visit seeds eight ingredients with dates relative to that day and an illustrative savings balance of $18.50. Inventory, shopping items, and savings are stored in browser `localStorage` for the current origin. Use the same URL and browser profile to retain your data. Clearing site data restores the sample state on the next visit.

Recipe matching uses ingredient names after normalizing case and whitespace. The match checks ingredient presence and ignores amounts, unit conversions, and substitutions. Past-date entries are excluded. Savings represents the entered value of ingredients marked as used. Actual cash savings will vary.

## Testing and assignment evidence

Run from the repository root:

```bash
node --test project/model.test.mjs
```

### Verified development environment

| Command | Verified version |
| --- | --- |
| `python3 --version` | Python 3.14.4 |
| `node --version` | Node.js v26.13.1 |
| `codex --version` | Codex CLI 0.172.0 |

`findmnt --mountpoint /data` confirmed that `/data` was mounted read/write. During final QA, a temporary file written at the workspace root was readable with identical contents under `/data`. The probe was removed, and a subsequent comparison confirmed that the workspace README and `/data/README.md` matched byte for byte.

### Verified test results

**Unit tests: 6 passed, 0 failed.** The tests cover calendar-day calculations and invalid dates, ingredient input validation, sample dates and recipe ordering, normalized matching and urgency tie-breaking, shopping-list deduplication, and counting ingredient value only once toward savings.

**Chromium browser flows: 2 passed, 0 failed.**

- The comprehensive QA flow covered inventory management, expiration filters, recipe-to-shopping-list actions, savings, reload persistence, and layouts from 320 to 1440 pixels. It recorded no browser console errors or failed requests. Automated axe scans reported zero violations across seven tested views and dialogs.
- The smoke flow independently checked expiration alerts, ingredient validation and editing, adding a missing recipe ingredient to the shopping list, persistence after reload, updated savings, and responsive layouts.

### Coding-agent assignment and revisions

The coding agent was asked to inspect the repository, preserve the assignment files and dev container configuration, and build a responsive household food inventory app with expiration alerts, recipe recommendations, a shopping list, and estimated savings. The work included sample data, input validation, tests, and launch instructions. The final QA request called for testing those workflows, reviewing accessibility and layout, and documenting the results and environment.

Keyboard testing showed that saving an ingredient edit lost focus when the list rerendered. The app now returns focus to the ingredient’s menu after an edit and moves focus to the page heading after removal. Screenshot review also revealed awkward headline wrapping and missing emoji glyphs in Chromium. The headline now wraps without a forced line break, and the decorative icons use inline SVG.

See the [ISTG 6005 quality assurance report](docs/qa-report.md) for the coding-agent brief, verified environment and bind mount, Git checkpoints, browser checks, and revisions.

The food photos are bundled in `project/assets` and sourced from Unsplash.

## Applied AI assignment workflow

Little Cloud Pantry Rescue helps household cooks and meal planners use their pantry stock and buy only what a recipe needs. This manual n8n 2.x workflow takes one request at a time. It runs separately from the browser app and uses its own invented pantry data.

### Inputs and outputs

In **Edit Fields → JSON Output**, enter a case ID, positive whole-number serving count, diet (`vegetarian` or `unrestricted`), mandatory ingredient names (an empty array is allowed), and pantry rows. Each row has a unique `name`, nonnegative `quantity`, `unit` (`g`, `ml`, or `each`), and a Boolean `vegetarian` flag. Use a zero-quantity row to allow a recipe to use an ingredient you need to buy. The [test cases](evidence/test-results.md) provide complete JSON examples.

**Meal Plan** returns a title, servings, ingredient amounts for the whole meal, preparation steps, and a shopping list. **Needs Review** returns the reasons for review with a null meal plan and an empty shopping list.

### Node roles

| Node | Role |
| --- | --- |
| Manual Trigger and Edit Fields | Start a run and supply one editable request. |
| Validate pantry request (Code) and Request ready? (IF) | Check the input and send incomplete or conflicting requests directly to result routing. |
| Basic LLM Chain and OpenAI Chat Model | Ask OpenAI to propose a meal using the listed ingredients, diet, and serving count. |
| Structured Output Parser | Require a recipe object with a title, servings, ingredients, and steps. |
| Validate plan and calculate shopping list (Code) | Check the recipe against the request and calculate each positive shortfall as required amount minus available amount. |
| Route result (IF) | Send passing results to **Meal Plan** and review results to **Needs Review**. |

### Set up, import, and run

1. Let the existing npm installation in `automation/` finish. From the repository root, run `cd automation` and then `npx --no-install n8n start`. Open `http://localhost:5678`. If you use a dev container, forward port `5678` in VS Code.
2. Create a workflow in n8n. Open the editor's three-dot menu, choose **Import from File**, and select [workflows/my-workflow.json](workflows/my-workflow.json). [n8n import and export docs](https://docs.n8n.io/workflows/export-import/)
3. Open **OpenAI Chat Model**. Create or select an OpenAI credential in n8n with an API key, API billing or credits, and access to the selected model. Choose an available chat model if `gpt-4o-mini` is unavailable. Keep the key in n8n's credential store. The chain sends the valid request's pantry and meal constraints to OpenAI, and API usage can incur charges.
4. Save the workflow and click **Execute workflow**. Inspect the output of **Meal Plan** or **Needs Review**. To test each case, replace **Edit Fields → JSON Output** with its complete example, run again, and record the observed branch and result in [the evidence file](evidence/test-results.md).
5. To revise the workflow, edit the chain prompt for recipe behavior or the Code nodes for validation and shopping calculations, save, then re-run the three cases. Restore the normal JSON example before exporting. Use the three-dot menu's **Download** option to export the workflow. Inspect the export for local credential references and private data before sharing it. Recipients configure their own OpenAI credential. [n8n import and export docs](https://docs.n8n.io/workflows/export-import/)

### Limitations

The model generates one meal per run. Recipe wording and amounts can vary. Shopping calculations use normalized names and exact unit matches. The workflow relies on the supplied vegetarian flags and checks the structured ingredient list. Review the recipe text, dietary suitability, allergens, and ingredient freshness before cooking. The workflow does not convert units, consider expiration dates, or update browser inventory. The workflow was tested in n8n using normal, incomplete, and challenging inputs. The execution outputs are saved in the evidence folder.
