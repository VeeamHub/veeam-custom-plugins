# Plugin Manager for Veeam Service Provider Console

A Veeam Service Provider Console (VSPC) plugin for installing, updating and removing other VSPC plugins from a catalog hosted on GitHub.

| Plugin | Description |
| --- | --- |
| [Autodeploy for VSPC](https://github.com/BaptisteTellier/autodeploy-vspc) | Build, deploy and manage Veeam Software Appliances for your tenants: cloud-init configuration disks, whole Veeam infrastructures on your hypervisor, and appliance settings. |
| [Autotask PSA](https://github.com/jolson-veeam/vspc-autotask-plugin) | Connect VSPC to Autotask PSA: map companies, bill measured usage to Autotask contracts, and open and close Autotask tickets from VSPC alarms. |
| [Plugin Manager](https://github.com/VeeamHub/veeam-custom-plugins) | Install, update and remove VSPC plugins from this catalog. |
| [Report Builder](https://github.com/VeeamHub/vspc-report-builder) | Build custom reports using VSPC REST API data. |

**Note:** While the plugin catalog is hosted in [this repository](catalog/plugins.json), each plugin lives in its own GitHub repository and publishes its signed `.nupkg` package as a release asset.

## 🚀 Quick start

1. Download `PluginManager.<version>.nupkg` from this repository's [releases](https://github.com/VeeamHub/veeam-custom-plugins/releases).
2. Upload it in **VSPC > Configuration > Catalog > Upload Custom Plugin**.
3. Wait 10 seconds
4. Refresh browser until the new plugin shows a status of `Configured`
5. Click on the newly installed Plugin Manager box

## 📗 Documentation

- [User Guide](docs/USER_GUIDE.md): how to install the Plugin Manager, its capabilities, and its limitations.
- [How to publish your plugin to the catalog](docs/PUBLISHING.md)
- [How the Plugin Manager works](docs/BUILD.md)

## ✍ Contributions

We welcome contributions from the community! We encourage you to create [issues](https://github.com/VeeamHub/veeam-custom-plugins/issues/new/choose) for Bugs & Feature Requests and submit Pull Requests. For more detailed information, refer to our [Contributing Guide](CONTRIBUTING.md).

To add your plugin to the catalog, follow [docs/PUBLISHING.md](docs/PUBLISHING.md).

## 🤝🏾 License

- [MIT License](LICENSE)
- The Veeam UI packages in [npm_packages/](npm_packages/) are not covered by the MIT License. They are Veeam's proprietary UI Kit, licensed under [npm_packages/LICENSE.txt](npm_packages/LICENSE.txt).

## 🤔 Questions

If you have any questions or something is unclear, please don't hesitate to [create an issue](https://github.com/VeeamHub/veeam-custom-plugins/issues/new/choose) and let us know!
