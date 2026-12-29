# cap-captcha-keycloak

[Keycloak](https://www.keycloak.org/) extension that protects the registration flow with the self-hostable [Cap CAPTCHA](https://trycap.dev/).

It adds a form action that verifies the Cap token on the server, and FreeMarker attributes that let your login theme render the widget. Like Keycloak's native reCAPTCHA, it covers registration only, not login.

The reasons behind the design are in [`doc/design-rationale.md`](doc/design-rationale.md).

## Disclaimer

This project is not affiliated with or endorsed by the Keycloak project or the cap / trycap.dev project.

## Prerequisites

- Keycloak. The [release](https://github.com/schwebke/cap-captcha-keycloak/releases) tags name the version we built and tested against; others likely work as well.
- A [Cap server](https://trycap.dev/guide/capd/), reachable from both the user's browser and the Keycloak server.
- A site key and its secret from that Cap server.

## Build

Optional: prebuilt jars are attached to each [release](https://github.com/schwebke/cap-captcha-keycloak/releases).

With Docker; the jars end up in `target/`:

```bash
./build.sh
```

Or with Java 17 and Maven; the jars end up in `src/*/target/`:

```bash
mvn clean compile package
```

| Jar | Content |
|---|---|
| `cap-captcha-keycloak.jar` | the extension |
| `cap-captcha-theme.jar` | optional [sample login theme](src/cap-captcha-theme/README.md) |

## Deploy

1. Copy `cap-captcha-keycloak.jar` into Keycloak's `providers/` directory. To use the sample theme, copy `cap-captcha-theme.jar` as well.
2. Restart Keycloak, running `kc.sh build` first if you start it with `--optimized`.

## Configure

The built-in `registration` flow cannot be edited, so you work on a copy.

1. *Authentication* → *Flows* → `registration` → **Action** menu → **Copy flow**. Name the copy, e.g. `registration cap`.

2. In the copy, delete the disabled **reCAPTCHA** execution.

3. Under the copied registration form, **Add execution** → **Cap Captcha**.

   <img src="doc/assets/cap-kc-01.png" width="600" alt="Add execution on the copied flow">

   <img src="doc/assets/cap-kc-02.png" width="600" alt="Select Cap Captcha from the execution list">

4. Set the execution to `REQUIRED` and open its config:

   | Field | Value |
   |---|---|
   | Alias | any descriptive name, e.g. `cap-captcha` |
   | Cap Instance URL | base URL of your Cap server without trailing slash, e.g. `https://cap.example.com` |
   | Cap Site Key | the site key |
   | Cap Secret | the secret of that site key |

   <img src="doc/assets/cap-kc-03.png" width="600" alt="Cap Captcha execution config form">

5. Open the copied flow, then **Action** menu → **Bind flow** → **Registration flow**. The flows list then shows it as the registration flow:

   <img src="doc/assets/cap-kc-04.png" width="600" alt="Bound registration flow in the flows list">

## Theme override (required)

The login theme has to render the widget; the extension does not inject it. Either deploy the [sample theme](src/cap-captcha-theme/README.md) and set **Realm settings** → **Themes** → **Login theme** to `cap-captcha`, or extend your own theme as described here.

The extension sets these FreeMarker attributes on the registration page:

| Attribute | Value |
|---|---|
| `capCaptchaRequired` | `true` if the execution is fully configured, otherwise not set |
| `capCaptchaInstanceUrl` | the Cap Instance URL |
| `capCaptchaSiteKey` | the Cap Site Key |

Add this block to your `register.ftl`, inside the registration `<form>`:

```html
<#if capCaptchaRequired??>
    <div class="form-group">
        <div class="${properties.kcInputWrapperClass!}">
            <cap-widget
                data-cap-api-endpoint="${capCaptchaInstanceUrl}/${capCaptchaSiteKey}/"
                required></cap-widget>
        </div>
    </div>
    <script>
        window.CAP_CUSTOM_WASM_URL = "${capCaptchaInstanceUrl}/assets/cap_wasm_bg.wasm";
        window.CAP_CUSTOM_HASHWX_URL = "${capCaptchaInstanceUrl}/assets/hashwx.wasm";
        window.CAP_PAKO_URL = "${capCaptchaInstanceUrl}/assets/pako_inflate.min.js";
    </script>
    <script src="${capCaptchaInstanceUrl}/assets/widget.js"></script>
</#if>
```

This is the self-hosted variant, which needs your Cap server to [serve the widget files](https://trycap.dev/guide/widget.html#self-hosting-the-widget). To load the widget from a CDN, use [Cap's standard script tag](https://trycap.dev/guide/widget.html#install) instead of the two `<script>` elements.

## Message bundle (required)

The sample theme already contains these keys. In your own theme, add them to `messages/messages_en.properties` and to every other locale you support; otherwise Keycloak shows the raw key on error.

```properties
capCaptchaFailed=CAPTCHA verification failed. Please try again.
capCaptchaNotConfigured=Cap Captcha is not configured. Contact the administrator.
```

## Content-Security-Policy

Keycloak's default policy works as it is. If you use a stricter one, follow [Cap's CSP documentation](https://trycap.dev/guide/widget.html#content-security-policy).

## How verification works

On submit, the extension verifies the token with your Cap server. Registration always fails closed: a missing or rejected token, an unreachable Cap server or a timeout (10 s) blocks the registration, and there is no option to bypass this. Details are in the [design rationale](doc/design-rationale.md#6-verify-semantics).

## Credits

Thanks to Keycloak for the original reCAPTCHA implementation — the FormAction skeleton and verify semantics on which this is based — and [CaptchaFox](https://github.com/CaptchaFox/keycloak-captchafox), whose Keycloak extension provided the initial registration FormAction template and code patterns adapted here.

## License

Apache License 2.0. See [LICENSE](LICENSE).
