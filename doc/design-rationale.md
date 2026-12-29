# Design Rationale — cap-captcha-keycloak

Why the extension is built the way it is, for maintainers. Installation and configuration are in [`../README.md`](../README.md).

## 1. Why registration-only

The scope is deliberately that of Keycloak's native reCAPTCHA (`RegistrationRecaptcha`): one `FormAction` in the registration flow. Keycloak ships no login-flow captcha; its `UsernamePasswordForm` has no captcha gate and its login templates have no captcha markup. Neither does this extension.

## 2. Cap API contract

The SPI relies on nothing but this:

- The widget submits its token in the form field `cap-token`.
- `POST <instance>/<site-key>/siteverify` with the JSON body `{"secret": "...", "response": "<token>"}` verifies it.
- A JSON response with `"success": true` means verified; anything else means rejected.

## 3. Architecture

Three classes in package `com.schwebke.keycloak.cap.authenticator`:

| Class | Role |
|---|---|
| `CapCaptchaConstants` | Shared constants, no logic. |
| `CapVerifier` | Static `verify(...)` → `boolean`, the server-side `siteverify` call. |
| `RegistrationCapCaptcha` | `FormAction` and `FormActionFactory`. Sets the FreeMarker attributes in `buildPage`, gates the registration in `validate`. |

The skeleton is adapted from the registration `FormAction` of [CaptchaFox's Keycloak extension](https://github.com/CaptchaFox/keycloak-captchafox), which itself derives from Keycloak's `AbstractRegistrationRecaptcha` / `RegistrationRecaptcha`. The page/validate flow, the requirement choices and the fail-closed error path follow that lineage. The verify URL, the JSON body and the attribute names are specific to Cap.

## 4. Decisions

| # | Decision | Reason |
|---|---|---|
| 1 | Configuration per execution | Same as Keycloak's reCAPTCHA; the Cap server is configurable because Cap is self-hosted. |
| 2 | No bypass-on-error option | A bypass would let bots register whenever the Cap server is down (§6). |
| 3 | Widget source is not a config field | Self-hosted or CDN is a choice of the theme, which loads the widget (§7). |
| 4 | No `remoteip` in the verify request | It is not part of Cap's `siteverify` contract (§2). |
| 5 | No automated tests | The code is a thin adapter; it is tested manually against a real Keycloak. |

## 5. Differences from Keycloak's reCAPTCHA

| Behavior | `RegistrationRecaptcha` | `RegistrationCapCaptcha` |
|---|---|---|
| Required config | site key, secret | instance URL, site key, secret |
| Widget script | injected with `form.addScript(...)` | loaded by the theme (§7) |
| Verify request | includes `remoteip` | `secret` and `response` only |
| Result | v3/Enterprise: score threshold and action match | verified or rejected |
| Error messages | bundled with Keycloak | defined by the theme (§8) |

## 6. Verify semantics

- **Fail closed.** `CapVerifier.verify` returns `true` only for `"success": true`. A rejected token, a network error, a timeout and an unparsable response all return `false`, and `validate` treats them the same. A blank token fails without a request. This matches `RegistrationRecaptcha`.
- **Timeout per request.** 10 s each for connect and socket, set on the `HttpPost`, so that Keycloak's shared HTTP client keeps its configuration.
- **Logging.** Exceptions go to Keycloak's `ServicesLogger.LOGGER.recaptchaFailed(e)`, which avoids a new log category. Our code never logs the token or the secret.

## 7. Theme strategy

**The theme loads the widget.** Keycloak's reCAPTCHA injects its script with `form.addScript(...)`. Cap's widget is a web component whose markup has to be in `register.ftl` anyway, so the script belongs there too. This leaves the choice between self-hosted and CDN, and the CSP setup, to the operator.

**The theme jar is separate.** A theme inside the extension jar would get in the way of operators with their own theme. The extension therefore only sets FreeMarker attributes, and the sample theme is an optional jar of its own.

**No third party in the self-hosted variant.** It sets every asset URL, because the widget loads any file whose URL is not set from a public CDN.

## 8. Error messages

The keys `capCaptchaFailed` and `capCaptchaNotConfigured` belong to the theme, not to the extension jar. This way operators control the wording and the locales, and the extension stays theme-agnostic. The price is a required setup step: without the entries, Keycloak shows the raw key.
