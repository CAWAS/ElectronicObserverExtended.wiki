ElectronicObserverExtended is distributed in 5 flavors.

七四式電子観測儀（拡張版）同时分发五个版本。

## 74eoe-cef(-full)

These 2 flavors use Cef (Chromium) as EOBrowser implementation. This is maintained upstream and should be the most feature-complete and stable one.

这两个版本使用基于 Cef (Chromium) 的 EOBrowser 实现。这个实现由上游维护，因此实现了最多的功能并且最为稳定。

## 74eoe-gecko(-full)

These 2 flavors use the [experimental EOBrowser implementation](https://github.com/CAWAS/GeckoBrowser) using GeckoFX (Firefox). This is still lack of many features. See known issues [here](https://github.com/CAWAS/GeckoBrowser/wiki/Known-Issues).

这两个版本使用基于 GeckoFX (Firefox) 的 [实验性 EOBrowser 实现](https://github.com/CAWAS/GeckoBrowser)。它仍然缺少相当多功能。已知问题在 [这里](https://github.com/CAWAS/GeckoBrowser/wiki/Known-Issues)。

## ~74eoe-net40~

~This flavor works with .Net Framework 4.0. None of the known browser implementations works there, so the bundled EOBrowser is no-op. Only users that are not able to use .Net Framework 4.5 should use this, potentially with external browsers like (old) Chrome or Firefox.~

~这个版本可以在 .Net Framework 4.0 下运行。所有已知的浏览器实现均无法使用，因此 EOBrowser 并不会启动。这个版本仅适合无法使用 .Net Framework 4.5 的环境。需要使用外部浏览器例如 Chrome 或 Firefox。~

Deprecated, see https://github.com/CAWAS/ElectronicObserverExtended/issues/4.

## `-full` vs. non `-full`

For Cef and Gecko flavors, the ones without `-full` do not contain core browser files, while the ones with `-full` come with everything. When upgrading, you may try the one without `-full` first, which hopefully saves you some downloading time.

对于 Cef 和 Gecko 版本，不含有 `-full` 的版本并不包含浏览器内核文件，而含有 `-full` 的版本包含。升级时可以首先尝试使用不含 `-full` 的版本。