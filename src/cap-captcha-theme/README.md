# Sample theme — `cap-captcha`

A minimal login theme that shows the Cap widget on the registration page, in the self-hosted variant. Use it as it is, or fold it into your own theme. Build, deployment and the Cap prerequisites are described in the [root README](../../README.md).

<img src="../../doc/assets/kc-example-theme-register.png" width="600" alt="Registration page rendered with the cap-captcha sample theme, showing the cap widget">

## Changes to upstream

The theme inherits from `keycloak.v2` and overrides one template, [`register.ftl`](src/main/resources/theme/cap-captcha/login/register.ftl). The `<#if capCaptchaRequired??>` block in it is the **only** change to upstream's `keycloak.v2/login/register.ftl`. Everything else, including the reCAPTCHA markup, is upstream's.

The theme also adds the two [message keys](../../README.md#message-bundle-required), in English and German.

## Select the theme

With `cap-captcha-theme.jar` deployed, set **Realm settings** → **Themes** → **Login theme** to `cap-captcha`.

<img src="../../doc/assets/kc-example-theme-settings.png" width="600" alt="Realm settings: set Login Theme to cap-captcha">

## Fold into an existing theme

1. Copy the `<#if capCaptchaRequired??>` block from [`register.ftl`](src/main/resources/theme/cap-captcha/login/register.ftl) into your theme's `register.ftl`, inside the registration `<form>`, e.g. right after `<@registerCommons.termsAcceptance/>`.
2. Add the two message keys to your theme's `messages_*.properties`.
