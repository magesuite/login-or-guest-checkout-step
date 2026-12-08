# MageSuite_LoginOrGuestCheckoutStep

## Overview

- Module: `MageSuite_LoginOrGuestCheckoutStep`
- Namespace: `MageSuite\LoginOrGuestCheckoutStep`
- Package: `creativestyle/magesuite-login-or-guest-checkout-step`
- GitLab repo: `magesuite/login-or-guest-checkout-step`
- Project: reusable MageSuite module (docs: Confluence MGSDEV "LoginOrGuestCheckoutStep (optional)", linked in README)
- Depends on:
  - `Magento_Checkout`: step navigator, `Onepage` layout processors, authentication and email components
  - `Magento_Customer`: ajax login controller, customer session, show-password component
  - `Magento_Captcha`: legacy login captcha and its `AjaxLogin` plugin
  - `Magento_ReCaptchaUi` / `Magento_ReCaptchaFrontendUi` (not declared): used by `Block/Checkout/LayoutProcessor.php`
  - `MageSuite_ThemeHelpers` (not declared): `MageSuite\ThemeHelpers\Block\Cms\CacheableBlock` in `register_section.xml`
  - theme-creativeshop (not declared): `images/icons/arrow_next.svg` in the KO templates, styling of `cs-login-or-guest`
- Admin config: Sales > Checkout, group `first_step` (default scope only)
- ACL: `MageSuite_LoginOrGuestCheckoutStep::checkout` (guards the whole `checkout` section)
- Config reader: `Helper/Configuration.php`

## Summary

Adds a first "Login" step to the Magento checkout in which a guest chooses between signing in with the reused Magento authentication form, continuing as a guest, and optionally registering an account (redirect to the registration form and back to checkout). Optionally the guest email field moves from the shipping step into this step. Logged-in customers skip the step and land on shipping, or on payment for virtual quotes; legacy captcha and reCAPTCHA are wired into the step's login form.

## Features

### 1. Login-or-guest checkout step

- Entry: `view/frontend/layout/checkout_index_index.xml`, component `login-or-guest` (`view/frontend/web/js/view/login-or-guest.js`) under `checkout.steps`, children `continue-as-guest` and `authentication` (`Magento_Checkout/js/view/authentication` with template `authentication.html`)
- Logic:
  - registers step `login-or-guest` in the step navigator with sort order 5 (before shipping)
  - logged in: navigates to `shipping`, or to `payment` for a virtual quote, only when the hash is empty or `login-or-guest` (`payment` also accepted for virtual quotes, so a page refresh stays on payment) (RK-1489, HAAR-4335)
  - mixin `js/view/step-navigator-mixin.js` blocks `navigateTo('login-or-guest')` for logged-in customers; `js/view/shipping-mixin.js` starts the shipping step hidden
  - toggles `cs-login-or-guest` / `cs-login-or-guest--active` classes on `#checkout` for theme styling
- Gotchas:
  - the mixins are registered in `view/base/requirejs-config.js`, not `view/frontend`
  - after a login that happens on this step, the subscription always navigates to `shipping`, also for a virtual quote; reload logic then handles it

### 2. Guest email in the first step (IPET-88, IPET-451, RK-221)

- Why: the guest enters the email before checkout step 1, so the login box is not needed later
- Entry: `Observer/AddRegisterSectionAndGuestEmailHandlersToCheckout.php` on `layout_load_before` (`etc/frontend/events.xml`), adds handle `guest_email` on `checkout_index_index`; `view/frontend/layout/guest_email.xml`
- Config: `checkout/first_step/show_email_field_for_guest`, default `0`
- Logic:
  - adds `Magento_Checkout/js/view/form/element/email` under `continue-as-guest` and disables the `customer-email` component of the shipping step
  - `continue-as-guest.js` validates the email before `stepNavigator.next()` and copies it to `checkout.steps.store-pickup.store-selector.customer-email` when that component exists (FC-397, store pickup)
- Gotchas:
  - the empty `tooltip.description` in the layout is required, otherwise the tooltip template fails to load (IPET-1683)
  - both flags are independent; RK-221 fixed the email depending on the register flag

### 3. Register section and redirect back to checkout (IPET-88, IPET-449)

- Entry: handle `register_section` added by the same observer; `view/frontend/layout/register_section.xml`, component `js/view/register-new-account.js`; controller `Controller/Customer/Account/Create.php` at `checkout/customer_account/create` (module added to the `checkout` front name in `etc/frontend/routes.xml`)
- Config: `checkout/first_step/show_register_section`, default `0`
- Logic:
  - the controller sets `before_auth_url` in the customer session to `checkout/index/index` and redirects to `customer/account/create`, so Magento returns to checkout after registration
  - the register text comes from CMS block `login-page-create-account`, rendered hidden in `#register-text-container` (`create-account-text.phtml`) and copied by JS; falls back to `registerText` from layout

### 4. Captcha and reCAPTCHA on the step's login form (MGS-4758, MGS-5760)

- Entry: `Block/Checkout/LayoutProcessor.php`, `layoutProcessors` item `login_or_guest_step_recaptcha` of `Magento\Checkout\Block\Onepage` (`etc/frontend/di.xml`); `Plugin/Customer/Controller/Ajax/NormalizeCaptchaFormId.php`, `around` plugin on `Magento\Customer\Controller\Ajax\Login::execute()`, frontend, sortOrder 10
- Logic:
  - adds `recaptcha` (when reCAPTCHA is enabled for `customer_login`) and legacy `captcha` (form id `user_login`, when `customer/captcha/enable`) to `login-or-guest.authentication`, display area `additional-login-form-fields`
  - the plugin rewrites the JSON body of every ajax login request to `captcha_form_id = user_login`
- Gotchas:
  - the plugin must run before `Magento\Captcha\Model\Customer\Plugin\AjaxLogin` (global, sortOrder 50), which rejects requests whose form id is missing while captcha is required ("Provided form does not exist")
  - the override applies to all ajax logins (header popup too), not only checkout
  - `around` is used only to change the request before the core plugin; nothing is skipped

## Known inaccuracies

- `etc/changelog.xml` 1.2.1 cites RK-632, which is an unrelated "Date of birth" ticket (the commit says `RRK-632`); later work (MGS-5760, MU-65, RK-1877, FC-397) has no changelog entries
- `etc/module.xml` does not sequence `Magento_ReCaptchaUi`, `Magento_ReCaptchaFrontendUi` and `MageSuite_ThemeHelpers`, which the code uses; composer `require` is empty
- `routes.xml` places the module `before="Magento_Customer"` on the `checkout` route, where `Magento_Customer` is not registered; the attribute has no effect

## Tests

- `Test/Integration/Controller/Customer/Account/CreateTest.php`: redirect to registration and `before_auth_url` set to checkout
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-login-or-guest-checkout-step/Test/Integration/` (run as in `mgs-cli`)
- Not covered: the observer, layout processor, captcha plugin and all JS step logic
