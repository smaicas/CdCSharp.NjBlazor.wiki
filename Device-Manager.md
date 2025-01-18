# 🌟 Feature: `Device Manager`

Nj Blazor has integrated system to allow responsive design.
It declares 1 class NjDeviceManager

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

It implements the `GetByWith` method to apply values depending on device size. 

### Basic Example

```razor
<h2>Device Manager</h2>

<NjDeviceManager @ref="_deviceManager" DeviceWidthChanged="StateHasChanged" />

<div>Value changed depending on device display: @(_deviceManager?.GetByWidth("ValueMobile", "ValueTablet", "ValueDesktop", "ValueLargeDesktop") ?? "DefaultValue")</div>

@code {
    NjDeviceManager? _deviceManager;
}

```
---
Enjoy.