# Swift Package Manager for ONNX Runtime — mirror

> **Mirror notice.** This is an unofficial, license-preserving **mirror** of
> [`microsoft/onnxruntime-swift-package-manager`](https://github.com/microsoft/onnxruntime-swift-package-manager)
> at **version 1.24.2** (upstream revision `b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2`).
> It was re-hosted because the original repository became unavailable (404), which broke
> Swift Package Manager resolution for projects that depend on it.
>
> - Source (`Package.swift`, `objectivec/`, `extensions/`, `swift/`) is copied verbatim from the upstream 1.24.2 tag.
> - The only change: the two `binaryTarget` URLs in `Package.swift` now point to this repository's
>   GitHub Release `1.24.2` assets instead of `download.onnxruntime.ai`. The **SHA256 checksums are
>   unchanged** — the uploaded archives are the exact same files
>   (`pod-archive-onnxruntime-c-1.24.2.zip`, `pod-archive-onnxruntime-extensions-c-0.13.0.zip`).
> - Licensed under the **MIT License** (see `LICENSE`), © Microsoft Corporation. ONNX Runtime
>   binaries are also MIT-licensed. This mirror is not affiliated with or endorsed by Microsoft.

---

A light-weight repository for providing [Swift Package Manager (SPM)](https://www.swift.org/package-manager/) support for [ONNXRuntime](https://github.com/microsoft/onnxruntime). The ONNX Runtime native package is included as a binary dependency of the SPM package.


SPM is the alternative to CocoaPods when desired platform to consume is mobile iOS.

## Note

The `objectivec/` directory is copied from the [ORT repo](https://github.com/microsoft/onnxruntime/tree/main/objectivec) and it's expected to match. It will be updated periodically/before release to merge new changes.

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft 
trademarks or logos is subject to and must follow 
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.
