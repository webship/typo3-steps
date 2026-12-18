<p align="center"><img src="https://raw.githubusercontent.com/webship/typo3-steps/2.0.x/assets/logo.svg" alt="TYPO3 logo" width="96"></p>

# typo3-steps

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship-js/typo3-steps) · [GitHub](https://github.com/webship/typo3-steps) · [Issues](https://github.com/webship/typo3-steps/issues) · [Releases](https://github.com/webship/typo3-steps/releases) · [Docs](https://webship.co/docs/webship-js/2.0.x/typo3-step-definitions) · [Webship-js](https://webship.co/docs/webship-js/2.0.x)
<!-- links:end -->

Cucumber step definitions for testing TYPO3 sites with
[webship-js](https://webship.co/docs/webship-js/2.0.x), a BDD browser
automation harness built on Playwright and Cucumber-js.

> Published on [npmjs.com](https://www.npmjs.com/package/@webship-js/typo3-steps)
> as `@webship-js/typo3-steps`.

The pack adds the steps a TYPO3 tester needs on top of webship-js's own
vocabulary (click, fill in, see, the accessibility audit), and the feature
files that prove every step against a real site.

- **Backend**: logging in by a handle from a users registry and logging
  out, the login error, the module menu, the page tree (select, expand,
  collapse, search, context menu, hidden pages), reading and clicking inside
  a module, notifications, messages and the cache actions.
- **Records**: the record form (FormEngine) with its tabs, fields,
  validation and its Save, Close and Delete buttons, dialogs, the content
  elements of the Page module (add, edit, hide, unhide, delete), and the
  tables and records of the List module.
- **Front end**: the main navigation with its dropdowns, mega menu and
  mobile navbar, the subnavigation, the breadcrumb, the language menu, page
  headings, content elements by type and by header, the accordion, the
  Indexed Search form and its results, forms of the form framework with
  their validation messages, the "page not found" answer and the generator.

Every step is proven on **TYPO3 13 LTS with the official Introduction
package** (`typo3/cms-introduction` 4.7 on the Bootstrap Package theme,
`bk2k/bootstrap-package` 15), built from scratch with DDEV on every CI run.

## What the steps rely on

| Area | Markup |
| --- | --- |
| Main navigation | `#mainnavigation a.nav-link-main`, `.nav-link-toggle`, `.dropdown-menu a.nav-link-dropdown`, `.nav-style-mega`, `.navbar-toggler` (Bootstrap Package) |
| Subnavigation, breadcrumb | `.subnav-nav a.subnav-link`, `ol.breadcrumb .breadcrumb-item` (Bootstrap Package) |
| Language menu | `#language_menu` / `ul.language-menu` (Bootstrap Package) |
| Content elements | `div.frame.frame-type-<CType>`, `.element-header` (TYPO3 Fluid Styled Content) |
| Accordion | `.accordion-item`, `.accordion-button`, `.accordion-body` (Bootstrap 5) |
| Search | `#tx-indexedsearch-searchbox-sword`, `.tx-indexedsearch-res`, `.tx-indexedsearch-info-noresult` (Indexed Search) |
| Forms | `form[id^="<identifier>"]`, `.form-navigation`, `.is-invalid` / `.has-error`, `.invalid-feedback` (form framework) |
| Backend login | `/typo3/login`: `#t3-username`, `#t3-password`, `#t3-login-submit`, `#t3-login-error` |
| Backend shell | `.scaffold`, `.scaffold-modulemenu a.modulemenu-action[data-modulemenu-identifier]`, `.toolbar-item-user`, the "Clear cache" toolbar item |
| Content frame | `iframe[name="list_frame"]` (`#typo3-contentIframe`): the module, its `h1` and its `.callout-*` / `.alert-*` messages |
| Page tree | `#typo3-pagetree-tree [role="treeitem"]` (`.node-name`, `.node-toggle`, `aria-expanded`, the `overlay-hidden` icon overlay), `typo3-backend-context-menu` |
| Notifications | `#alert-container typo3-notification-message` |
| Record form | FormEngine in the content frame: `.form-group` with its label, `[data-formengine-input-name]`, `[role="tab"]`, `.has-error`, `button[name="_savedok"]`, `.t3js-editform-close`, `.t3js-editform-delete-record` |
| Dialogs, wizard | `typo3-backend-modal .modal` (`.modal-title`, `.modal-footer button`), `typo3-backend-new-record-wizard` in the top document |
| Page module | `.t3-page-column` (`.t3-page-column-title`), `.t3-page-ce[data-uid]`, `.t3-page-ce-hidden`, `typo3-backend-new-content-element-wizard-button` |
| List module | `.recordlist` (`.recordlist-heading-title`), `tr[data-uid]` (`.col-title`, `.col-control`, `.icon-overlay-hidden`) |

The backend steps follow the markup of the TYPO3 13 backend and need an
English backend (labels such as "Page", "List" and "New subpage" are matched
as text; a module can also be named by its identifier). The content
element, search and form steps follow markup TYPO3 itself renders, so they
work on any theme that keeps it. The navigation,
subnavigation, breadcrumb and language steps follow the Bootstrap Package
theme; a site on another theme needs its own steps for those.

The feature files assert the paths, labels and copy of the Introduction demo
content (`/content-examples/interactive/accordion`, "Media Left", ...). The
steps carry no site data: every label, title and phrase is an argument, so
replace those values with your own content when you copy a feature.

## From nothing to a green run

What the machine needs: Docker, [DDEV](https://ddev.com), git, and Node.js 24
or later with npm. PHP, Composer and the database run in DDEV's containers.

**1. The TYPO3 site.** The pack's own build script installs TYPO3 13 LTS with
the Introduction package in a DDEV project and creates the accounts of
[Test users](#test-users); it takes about a minute.

```bash
git clone https://github.com/webship/typo3-steps.git
mkdir typo3-site && cd typo3-site
bash ../typo3-steps/scripts/build-site.sh
cd ..
```

The site answers at `https://typo3-intro.ddev.site`. With
`DDEV_PROJECT=<name>` in front of the script, the project and the address are
`<name>` and `https://<name>.ddev.site`.

In the [Webship Workspace](https://github.com/webship/workspace), its TYPO3
plugin builds the site instead, TYPO3 13 LTS with the Introduction package, in
a sites folder of the workspace (`test/` here; `dev/`, `sandboxes/` and
`demos/` work the same):

```bash
bash core/scripts/plugins.sh --require typo3 --with-needs
bash core/scripts/plugins.sh --activate typo3 --with-needs
bash core/scripts/plugins.sh --install typo3
bash test/cmd-typo3-project.sh mysite --install --add-users
```

That site answers at `https://mysite.ddev.site`. Its accounts are the plugin's
(`administrator`, an administrator, and `editor`, in the "Advanced editors"
group, each with the password `dD.123123ddd`; step 3 names them). The features of
[`tests/features/`](tests/features/) pass there too, but for two lines: the
site name the script gives, and the "Extensions" module, which TYPO3 shows to
a system maintainer (the script's `admin` is one, the plugin's `administrator`
is not).

**2. A test project.**

```bash
mkdir typo3-tests && cd typo3-tests
npm init -y
npm install --save-dev webship-js @webship-js/typo3-steps
npx init-webship-js
```

`npx init-webship-js` writes `cucumber.js`, `playwright.config.ts`, the
`tests/` folders with a first feature and the `npm test` scripts, and installs
Chromium. npm usually runs it already when it installs webship-js; a second
run changes nothing.

**3. `cucumber.js`.** Replace the file with the wiring of the pack: the step
files of webship-js and of the pack, the address of the site, and the accounts
(the JSON of [Test users](#test-users)).

```javascript
module.exports = {
  default: {
    requireModule: ['tsx/cjs'],
    require: [
      'node_modules/webship-js/tests/step-definitions/**/*.js',
      'node_modules/@webship-js/typo3-steps/tests/step-definitions/**/*.js',
      'tests/step-definitions/**/*.js',
    ],
    paths: ['tests/features/**/*.feature'],
    format: ['@cucumber/pretty-formatter', 'json:tests/reports/cucumber_report.json'],
    worldParameters: {
      launchUrl: process.env.LAUNCH_URL || 'https://typo3-intro.ddev.site',
      // The waits webship-js adds around each page, scenario and step (milliseconds).
      minWaitTime: { page: 3000, before_scenario: 0, after_scenario: 0, before_step: 0, after_step: 0 },
      users: {
        admin: { username: 'admin', password: 'Introduction!23' },
        editor: { username: 'editor', password: 'Editor!Review23' },
      },
    },
  },
};
```

On a site from the Webship Workspace (step 1), the accounts are the plugin's:
`admin: { username: 'administrator', password: 'dD.123123ddd' }` and
`editor: { username: 'editor', password: 'dD.123123ddd' }`. Its address goes in
`LAUNCH_URL` (step 5).

**4. A first feature**, `tests/features/first-run.feature`:

```gherkin
Feature: First run
  Scenario: The editor opens the Page module
    Given I am a logged in user with the "editor" user
    When I open the "Page" module
    Then the "Page" module should be active

  Scenario: A visitor opens the Features page from the main menu
    Given I am on the homepage
    When I open the "Features" menu item
    Then I should be on "/features"
```

**5. Run it.**

```bash
npm test
```

(`LAUNCH_URL=https://mysite.ddev.site npm test` for a site at another address.)
A green first run prints every step, then the summary (the starter feature of
`npx init-webship-js` and the two scenarios above, passed) and the HTML report
it wrote:

```
3 scenarios (3 passed)
8 steps (8 passed)
0m06.000s (executing steps: 0m05.900s)
[webship-js] HTML report → …/tests/reports/cucumber_report.html
```

From there, copy the features of [`tests/features/`](tests/features/): together
they use every step of the pack. Replace the titles, labels and texts of the
Introduction package with those of your site.

### What the suite tests

The features of this repository run every step of the pack against the
Introduction site, in CI on every change: logging in and out of
the backend, a refused login, the modules of an administrator and of an editor,
the page tree (select, expand, collapse, filter, context menu, hidden pages),
the life of a page and its content (create with validation, enable, add, edit,
hide, show and delete content elements in the Page and List modules, rename,
hide and delete the page), the caches, and on the front end the main
navigation with its dropdowns, mega menu and mobile navbar, the subnavigation
and breadcrumb, the language menu, content elements, the accordion, Indexed
Search, the contact form with its validation, the 404 page, the generator and
an accessibility audit.

Not tested: files and the Filelist module, backend users and groups (the suite
never creates accounts), the frontend login, workspaces, the scheduler,
extensions and site configuration, and the form editor beyond its list of
forms. The backend deletes by flagging: the pages and content elements the
suite deletes stay in the Recycler.

## Requirements

- Node.js 24 or later
- A webship-js 2.0 test project

## Install

```bash
npm install --save-dev webship-js @webship-js/typo3-steps
```

Then add its steps to `cucumber.js`, after those of webship-js, as in [From nothing to a green run](#from-nothing-to-a-green-run).

In the [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x) (container-based, DDEV by default), the [`@webship.co/workspace-typo3`](https://webship.co/docs/webship-workspace/1.0.x/plugins/typo3) plugin builds a site and wires this pack into its tests: see [its Install section](https://github.com/webship/workspace-typo3#install).

## Quick start

1. Add the step files of the pack to the `require` array of your
   `cucumber.js`:

   ```javascript
   require: [
     'node_modules/webship-js/tests/step-definitions/**/*.js',
     'node_modules/@webship-js/typo3-steps/tests/step-definitions/*.js',
     'tests/step-definitions/**/*.js',
   ],
   ```

2. Point `launchUrl` at your TYPO3 site:

   ```javascript
   worldParameters: {
     launchUrl: process.env.LAUNCH_URL || 'https://your-typo3-site.example',
   },
   ```

3. For the backend steps, name the accounts the scenarios log in as (see
   [Users registry](#users-registry)).

4. Copy a feature file from [`tests/features/`](tests/features/) into the
   `tests/features/` directory of your project and replace the menu labels,
   paths and phrases with those of your site.

5. Run the suite:

   ```bash
   npx cucumber-js
   ```

## Users registry

Feature files never carry credentials. The `users` block of
`worldParameters` maps the handle a scenario uses to a backend account:

```javascript
worldParameters: {
  users: {
    admin:  { username: process.env.TYPO3_ADMIN_USER || 'admin',   password: process.env.TYPO3_ADMIN_PASS },
    editor: { username: process.env.TYPO3_EDITOR_USER || 'editor', password: process.env.TYPO3_EDITOR_PASS },
  },
},
```

```gherkin
Given I am a logged in user with the "editor" user
```

Accounts are configuration: create them once when the site is built, never
from a feature. On the command line that is

```bash
vendor/bin/typo3 backend:user:create --username=editor --password='...' --email=editor@example.com --groups=<group ids> --no-interaction
```

The steps log in through the login form of `/typo3`. An account with
multi-factor authentication stops at the code form, which the steps do not
fill in; use accounts without it for automated tests.

## Users and roles

The accounts this suite signs in as, each with a real role of TYPO3 (the build makes them with its own tools).

| User | Role in TYPO3 | What they can do |
| --- | --- | --- |
| `admin` | admin (+ system maintainer) | Everything in the backend |
| `editor` | backend user group (custom, e.g. Editors) | Pages and content the group allows |

Roles as TYPO3 documents them: https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/Administration/UserManagement/BackendPrivileges/Index.html

## Test users

The accounts this repository's suite logs in as, exactly as `cucumber.js` lists
them in `worldParameters.users` (the default values; each one can be replaced
through `TYPO3_ADMIN_USER` / `TYPO3_ADMIN_PASS` and `TYPO3_EDITOR_USER` /
`TYPO3_EDITOR_PASS`). [`scripts/build-site.sh`](scripts/build-site.sh) creates
them on the local test site, and CI does the same on the runner: `typo3 setup`
creates `admin` (an administrator), `backend:user:create` the `editor`, a member
of the "Advanced editors" group of the demo content. They are placeholder
credentials of that throwaway site, not of any real one.

```json
{
  "admin": { "username": "admin", "password": "Introduction!23" },
  "editor": { "username": "editor", "password": "Editor!Review23" }
}
```

## The backend and its content frame

The backend is a shell around an iframe. The module menu, the toolbar, the
page tree and the notifications are in the top document; the module itself
is in the content frame (`iframe[name="list_frame"]`). webship-js's own `I
should see "..."` only reads the top document. The steps of this pack look
in the right document on their own (`I should see "..." in the module`, `I
click "..." in the module`), so a feature never switches frames.

## What is included

| Path | Purpose |
| --- | --- |
| `tests/step-definitions/typo3-backend.steps.js` | The backend steps: session, modules, page tree, notifications, caches. |
| `tests/step-definitions/typo3-backend-records.steps.js` | The record steps: record form, dialogs, Page module content elements, List module. |
| `tests/step-definitions/typo3.steps.js` | The front-end steps. |
| `tests/step-definitions/typo3-helpers.js`, `typo3-backend-helpers.js` | Shared helpers (no steps): the wait budget, whole-label matching, friendly errors, the users registry, the content frame, the page tree. |
| `tests/features/*.feature` | The features that prove the steps against the Introduction site; see [`tests/features/README.md`](tests/features/README.md). |
| `scripts/build-site.sh` | Builds the TYPO3 Introduction site with [DDEV](https://ddev.com/). |
| `.github/workflows/test.yml` | CI: builds the site, checks the examples, runs the dry run and the full suite on every push and pull request. |

## Step catalogue

### Backend

| Step | Type |
| --- | --- |
| `I am a logged in( backend) user with the "<handle>" user` | Given |
| `I log in to the backend as "<username>" with password "<password>"` | When |
| `I log out( of the backend)` | When |
| `I am not logged in` | Given |
| `I should( not) be logged in( as "<handle>")` | Then |
| `I should( not) see a login error` / `the login error "<text>"` | Then |
| `I open the "<module>" module` | When |
| `I should( not) see the "<module>" module` | Then |
| `the "<module>" module should( not) be active` | Then |
| `I should( not) see "<phrase>" in the module` | Then |
| `the module heading should( not) be "<title>"` | Then |
| `I click "<label>" in the module` | When |
| `I should( not) see the (success\|info\|notice\|warning\|error) message "<text>" in the module` | Then |
| `I select the "<path>" page in the page tree` | When |
| `I (expand\|collapse) the "<path>" page in the page tree` | When |
| `I should( not) see the "<path>" page in the page tree` | Then |
| `the "<path>" page should( not) be hidden in the page tree` | Then |
| `I search the page tree for "<words>"` | When |
| `I choose "<action>" from the context menu of the "<path>" page` | When |
| `I should( not) see the notification "<text>"` | Then |
| `I flush (the frontend\|all) caches` | When |
| `I clear the cache of the page` | When |

A module is named by its label ("Page"), by "Group > Label" when two
modules share a label ("Admin Tools > Settings"), or by its identifier
("web_layout"). A page of the page tree is named by its title, or by its
path from a page that is already shown ("Congratulations > Content Examples
> Text > Rich Text"); every page on the path is expanded on the way.

Notifications leave the screen after one to five seconds. The steps keep a
log of the notifications of the session from the login step on, so `I
should see the notification "..."` also finds one that is already gone. An
assertion uses a notification up: a second assertion needs a second
notification.

### Records

| Step | Type |
| --- | --- |
| `I fill in the "<label>" record field with "<value>"` | When |
| `I select "<option>" in the "<label>" record field` | When |
| `I open the "<label>" record tab` | When |
| `I save the record` | When |
| `I close the record` | When |
| `I delete the record` | When |
| `the "<label>" record field should( not) contain "<text>"` | Then |
| `the "<label>" record field should( not) be marked as invalid` | Then |
| `I (confirm\|cancel) the dialog` | When |
| `I press "<label>" in the dialog` | When |
| `I should( not) see the dialog "<title>"` | Then |
| `I add a "<type>" content element to the "<column>" column` | When |
| `I should( not) see the "<header>" content element in the page module` / `in the "<column>" column` | Then |
| `I (edit\|hide\|unhide\|delete) the "<header>" content element` | When |
| `the "<header>" content element should( not) be hidden` | Then |
| `I should( not) see the "<table>" table in the list module` | Then |
| `I should( not) see the record "<title>" in the "<table>" table` | Then |
| `I (edit\|hide\|unhide\|delete) the record "<title>" in the "<table>" table` | When |
| `the record "<title>" in the "<table>" table should( not) be hidden` | Then |
| `there is no "<path>" page` | Given |

A page is created, edited, enabled, disabled and deleted through the
context menu of the page tree (`I choose "New subpage" from the context menu
of the "<path>" page`) and the record form. A new page is hidden until it is
enabled. `Given there is no "<path>" page` deletes a page a scenario is about
to create when an earlier run left it behind, and does nothing otherwise.

A logged in backend user previews hidden pages and content on the website.
A scenario that checks what a visitor sees starts with `Given I am not
logged in`.

### Front end

| Step | Type |
| --- | --- |
| `I open the "<label>" menu item` | When |
| `I should( not) see the "<label>" menu item` | Then |
| `the "<label>" menu item should( not) be (current\|active)` | Then |
| `I open the dropdown of the "<label>" menu item` | When |
| `I open the (content examples )mega menu` | When |
| `I open the "<label>" dropdown link` | When |
| `I should( not) see the "<label>" dropdown link` | Then |
| `I open the "<label>" subnavigation item` | When |
| `I should( not) see the "<label>" subnavigation item` | Then |
| `I should( not) see the breadcrumb` | Then |
| `the breadcrumb should( not) contain "<label>"` / `"<label>" should( not) be in the breadcrumb` | Then |
| `I switch to the "<language>" language` | When |
| `the "<language>" language should( not) be available` | Then |
| `I should( not) be viewing the "<title>" page` | Then |
| `I should( not) see a "<type>" content element` | Then |
| `I should see <count> "<type>" content elements` | Then |
| `I should( not) see "<phrase>" in the "<header>" content element` | Then |
| `I (open\|close) the "<label>" accordion panel` | When |
| `the "<label>" accordion panel should( not) be open` | Then |
| `I should( not) see "<phrase>" in the "<label>" accordion panel` | Then |
| `I search the site for "<words>"` | When |
| `I should( not) see search results` / `I should see no search results` | Then |
| `I should( not) see "<title>" in the search results` | Then |
| `I submit the "<identifier>" form` | When |
| `the "<label>" field should( not) be marked as invalid` | Then |
| `I should( not) see the error "<message>" for the "<label>" field` | Then |
| `I should( not) be on the 404 page` | Then |
| `the page generator should( not) (be\|start with\|contain) "<text>"` | Then |

A language is named by its label in the menu ("Deutsch"), its title
("German") or its code ("de-DE"). The language a page declares is checked
with webship-js's own `the page language should be "de-DE"`.

### Accessibility

The accessibility audit is part of webship-js (axe-core), so the pack adds
no step of its own. [`tests/features/accessibility-audit.feature`](tests/features/accessibility-audit.feature)
shows how to hold the front page, content pages, pages with a form and the
backend login page at a level: `the page should have no serious
accessibility violations`, `the page should have no accessibility
violations`, `every form field should have an accessible label`, `the page
should not violate the accessibility rule "<rule>"`.

### Conventions

- Every Then step takes `should` or `should not`, and every step that names
  an actor takes `I`, `we` or no pronoun.
- Labels of menu items, links, panels and headers are matched as a whole:
  "Page" does not match "Pages". Phrases inside a content element, a panel
  or an error message are matched as a case-sensitive part of the text.
- Every failure is a friendly message with a hint, not a Playwright stack.
- Assertions wait on their locator for the `minWaitTime.page` budget (at
  least 10 seconds); no step reads the page once or sleeps.
- `npm run test:examples` checks that every `Example #n:` line of a step
  docblock matches its own step and no webship-js core step, and that every
  feature step is defined exactly once. `npm run test:paths` checks that a
  feature or a scenario named on the command line runs alone. CI runs both
  before the dry run.

The Gherkin examples of every step are in its docblock in
[`tests/step-definitions/`](tests/step-definitions/).

## Running the tests of this repository

The CI workflow builds its own TYPO3 site with DDEV on every run. To run the
same suite on your machine:

```bash
npm install

# Build TYPO3 13 LTS with the Introduction package as a DDEV project.
mkdir .typo3-site && cd .typo3-site
bash ../scripts/build-site.sh
cd ..

# Run the suite against it.
LAUNCH_URL=https://typo3-intro.ddev.site npx cucumber-js
```

`scripts/build-site.sh` installs TYPO3 with `typo3 setup`, adds
`typo3/cms-introduction`, creates the `editor` account of the users registry
(a member of the "Advanced editors" group of the demo content), and applies two corrections the demo content needs
on TYPO3 13.4: it runs the upgrade wizard that turns the search plugin into
a content element, and it makes Indexed Search use its own result templates
(those of Bootstrap Package 15 call a ViewHelper that TYPO3 13.4 no longer
ships).

### Lanes, subsets and the settings webship-js reads

- `npx cucumber-js tests/features/search.feature` runs one feature and `npx cucumber-js tests/features/search.feature:<line>` one scenario (the line of its `Scenario:`); the paths of `cucumber.js` are left out when the command line names any.
- `FEATURES=tests/features/a.feature,tests/features/b.feature npm test` runs a subset of the feature files; `CUCUMBER_TAGS=@critical npm test` runs a tag lane (the default run leaves `@wip` out).
- `cucumber.js` carries the `video` block (`WEBSHIP_VIDEO=on-failure` records the browser) and the `javascript` block (`WEBSHIP_JS_ERROR_MODE=fail` fails a scenario on a JavaScript error; `@js-off` silences one scenario) that webship-js reads.
- The step timeout is webship-js's own (45 seconds, set when it loads); `WEBSHIP_STEP_TIMEOUT=<milliseconds>` changes it, a `timeout` key in `cucumber.js` does not.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.

## License

MIT. See [LICENSE](LICENSE).

## Logo

The TYPO3 logo in this README comes from Simple Icons 16.37.0 (CC0-1.0), filled with the colour the set lists for the brand. The TYPO3 name and logo are trademarks of their owner; this pack is not affiliated with or endorsed by them.
