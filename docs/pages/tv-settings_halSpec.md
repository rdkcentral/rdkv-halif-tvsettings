
# TV Settings HAL Documentation

## Table of Contents

- [Acronyms, Terms and Abbreviations](#acronyms-terms-and-abbreviations)
- [Description](#description)
- [Component Runtime Execution Requirements](#component-runtime-execution-requirements)
  - [Initialization and Startup](#initialization-and-startup)
  	- [Table Format](#table-format) 
  - [Threading Model](#threading-model)
  - [Process Model](#process-model)
  - [Memory Model](#memory-model)
  - [Power Management Requirements](#power-management-requirements)
  - [Asynchronous Notification Model](#asynchronous-notification-model)
  - [Blocking calls](#blocking-calls)
  - [Internal Error Handling](#internal-error-handling)
  - [Persistence Model](#persistence-model)
- [Non-functional requirements](#non-functional-requirements)
  - [Logging and debugging requirements](#logging-and-debugging-requirements)
  - [Memory and performance requirements](#memory-and-performance-requirements)
  - [Quality Control](#quality-control)
  - [Licensing](#licensing)
  - [Build Requirements](#build-requirements)
  - [Variability Management](#variability-management)
  - [Platform or Product Customization](#platform-or-product-customization)
- [Interface API Documentation](#interface-api-documentation)
  - [Theory of operation and key concepts](#theory-of-operation-and-key-concepts)
  - [Public API Coverage](#public-api-coverage)
  - [Diagrams](#diagrams)

## Acronyms, Terms and Abbreviations

- `AI` - Artificial Intelligence
- `ALS` - Ambient Light Sensor
- `API` - Application Programming Interface
- `CIE` - Commission Internationale de l'Éclairage (International Commission on Illumination)
- `CMS` - Color Management System
- `CPU` - Central Processing Unit
- `DB` - Database
- `DPPDB` - Default Picture Profile Database
- `DV` - Dolby Vision
- `FMM` - Filmmaker Mode
- `HAL` - Hardware Abstraction Layer
- `HDMI` - High-Definition Multimedia Interface
- `HDR` - High Dynamic Range
- `HDR10` - High Dynamic Range 10-bit (static metadata HDR format)
- `HLG` - Hybrid Log-Gamma
- `IP` - Internet Protocol
- `LDIM` - Local Dimming
- `MEMC` - Motion Estimation and Motion Compensation
- `MPEG` - Moving Picture Experts Group
- `OEM` - Original Equipment Manufacturer
- `OPPDB` - Override Picture Profile Database
- `PQ` - Picture Quality
- `RGB` - Red, Green, Blue
- `SDR` - Standard Dynamic Range
- `SoC` - System on Chip
- `TGAMMA` - Target display gamma (Dolby Vision calibration)
- `TMAX` - Target display maximum luminance (Dolby Vision calibration)
- `TMIN` - Target display minimum luminance (Dolby Vision calibration)
- `TV` - Television
- `UHD` - Ultra High Definition
- `WB` - White Balance
- `Rx`, `Ry`, `Gx`, `Gy`, `Bx`, `By` - CIE 1931 x and y chromaticity coordinates of the target display red, green and blue primaries (Dolby Vision calibration)
- `Wx`, `Wy` - CIE 1931 x and y chromaticity coordinates of the target display white point (Dolby Vision calibration)

## Description

The TV Settings HAL provides APIs for adjusting picture quality through panel settings, backlight control, and ambient light sensor integration.

```mermaid
%%{ init : { "theme" : "forest", "flowchart" : { "curve" : "linear" }}}%%
flowchart TD
Caller <--> x[TV Setting HAL] 
x[TV Setting HAL] <--> y[Video/Picture Quality Driver]
style Caller fill:#99CCFF,stroke:#333,stroke-width:0.3px
style y fill:#fc9,stroke:#333,stroke-width:0.3px
style x fill:#9f9,stroke:#333,stroke-width:0.3px
```
	
## Component Runtime Execution Requirements

### Initialization and Startup

The caller must initialize the HAL by calling `TvInit()`, which loads the platform picture quality capabilities and establishes communication with the picture quality drivers. Default values are maintained in the default picture profile database. Values modified through the TV Settings HAL APIs are maintained in the override picture profile database. The HAL is responsible for storing this picture profile data in the database.

The picture profile database contains the following five types of tables:
1. Picture property table, which maintains all picture properties for a given picture mode, video format and video source.
2. Picture mode association table, which maintains the association between a video source and video format and a picture mode.
3. White balance table, which maintains the calibrated white balance values for every color temperature and video source.
4. Gamma table, which maintains the calibrated gamma values for every color temperature.
5. TMAX table, which maintains the TMAX value for every local dimming level.

If the input source, picture mode and video format have not been set or specified, they default to "IP", "Entertainment" and "SDR" respectively. Any parameter change that depends on these values is applied to the default context.

- Platform-specific TV picture configuration capabilities are defined in configuration files.
- Example configuration files are available in the config directory.
- These files describe the picture quality features supported by the platform and their capabilities. Capability APIs such as `GetBacklightCaps()` and `GetBrightnessCaps()` use this configuration to report the platform capabilities at runtime.
- `TvInit()` initializes the default picture profile database. The SoC vendor defines the default parameters based on the capabilities of the target platform.
- On every boot, the default picture profile database is copied to the override picture profile database.
  
#### Table Format
##### Picture Property Table
| Video Source | Video Format | Picture Mode | Picture Property |
| --- | --- | --- | --- |
| HDMI1 | SDR | Standard/Entertainment | Brightness |
|  |  |  | Contrast |
|  |  |  | Sharpness |
|  |  |  | Saturation |
|  |  |  | Hue |
|  |  |  | Backlight |
|  |  |  | Dolby Mode |
|  |  |  | Aspect Ratio |
|  |  |  | Color Temperature |
|  |  |  | Dimming Mode |
|  |  |  | Local Dimming Level |
|  |  |  | Low Latency |
|  |  |  | CMS State |
|  |  |  | CMS Saturation RED |
|  |  |  | CMS Saturation BLUE |
|  |  |  | CMS Saturation GREEN |
|  |  |  | CMS Saturation YELLOW |
|  |  |  | CMS Saturation CYAN |
|  |  |  | CMS Saturation MAGENTA |
|  |  |  | CMS Hue RED |
|  |  |  | CMS Hue BLUE |
|  |  |  | CMS Hue GREEN |
|  |  |  | CMS Hue YELLOW |
|  |  |  | CMS Hue CYAN |
|  |  |  | CMS Hue MAGENTA |
|  |  |  | CMS Luma RED |
|  |  |  | CMS Luma BLUE |
|  |  |  | CMS Luma GREEN |
|  |  |  | CMS Luma YELLOW |
|  |  |  | CMS Luma CYAN |
|  |  |  | CMS Luma MAGENTA |
|  |  |  | Custom White Balance Gain RED |
|  |  |  | Custom White Balance Gain GREEN |
|  |  |  | Custom White Balance Gain BLUE |
|  |  |  | Custom White Balance Offset RED |
|  |  |  | Custom White Balance Offset GREEN |
|  |  |  | Custom White Balance Offset BLUE |
|  |  |  | Precision Detail |
|  |  |  | SDR Gamma |
|  |  |  | Local Contrast Enhancement |
|  |  |  | MPEG Noise Reduction |
|  |  |  | Digital Noise Reduction |
|  |  |  | AI Super Resolution |
|  |  |  | MEMC |
|  |  |  | Multi-Point White Balance |
|  |  |  | Dolby Vision Calibration |
|  |  |  | Backlight Mode |
|  |  |  | Backlight Dimming Level |
|  |  | Vivid/Dynamic | Repeat as Standard |
|  |  | EnergySaving | Repeat as Standard |
|  |  | Custom/Expert | Repeat as Standard |
|  |  | Theater/Movie | Repeat as Standard |
|  |  | Game | Repeat as Standard |
|  |  | Sports | Repeat as Standard |
|  |  | Graphics | Repeat as Standard |
|  |  | FilmMaker | Repeat as Standard |
|  |  | Vivid2/Dynamic2 | Repeat as Standard |
|  |  | AI PQ | Repeat as Standard |
|  |  | Dark | Repeat as Standard |
|  |  | Bright | Repeat as Standard |
|  |  | IQ | Repeat as Standard |
|  |  | Disable | Not applicable (PQ processing is disabled) |
|  | HDR10 | Repeat as SDR |
|  | HLG | Repeat as SDR |
|  | DV | Repeat as SDR |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tuner | Repeat as HDMI1 |
| IP | Repeat as HDMI1 |
| Composite | Repeat as HDMI1 |

Note: For products that expose Dolby Vision (DV) Dark and Bright as picture modes, these options are listed in the `PictureMode` section of the PQ capability configuration file and defined in `tvPQModeIndex_t` (for example, `PQ_MODE_DARK` and `PQ_MODE_BRIGHT`). Such products should use `SetTVPictureMode()` and `GetTVPictureMode()` for these options instead of the Dolby Vision mode APIs. Other products may continue to expose DV modes as picture properties through `DolbyVisionMode`. `tvDolbyMode_t` is retained for backward compatibility and will be deprecated.

The PQ capability configuration file uses a nested capability structure in which each picture mode lists the video formats it supports, and each video format lists the video sources it supports. The option names and index values in the capability file map to the enum values in `tvTypes.h`. The following excerpt from `config/pq_capabilities.json` shows Dark and Bright as picture modes that apply only to Dolby Vision content, alongside a regular picture mode:

```json
"PictureMode": {
    "platformSupport": true,
    "rangeInfo": {
        "options": ["Standard", "Sports", "Theater", "Game", "Dark", "Bright", "IQ", "EnergySaving", "Vivid", "AI PQ"]
    },
    "context": {
        "Standard": {
            "SDR":   ["IP", "Tuner", "HDMI1", "HDMI2", "HDMI3", "HDMI4", "Composite1"],
            "HLG":   ["IP", "Tuner", "HDMI1", "HDMI2", "HDMI3", "HDMI4"],
            "HDR10": ["IP", "Tuner", "HDMI1", "HDMI2", "HDMI3", "HDMI4"]
        },
        "Dark": {
            "DV": ["IP", "HDMI1", "HDMI2", "HDMI3", "HDMI4"]
        },
        "Bright": {
            "DV": ["IP", "HDMI1", "HDMI2", "HDMI3", "HDMI4"]
        }
    }
}
```

For HDR video formats (HDR10 and HLG) on Dolby VS12 platforms, Dolby modes (for example, Dark and Bright) can be used. For these formats, the Dolby modes are configured in the `DolbyVisionMode` section of the capability file, which lists the supported HDR picture modes, HDR video formats and video sources in the same nested structure.

##### Picture Association Table
| Video Source | Video Format | Picture Mode |
| --- | --- | --- |
| HDMI1 | SDR | Standard/Entertainment |
|  |  | Vivid/Dynamic |
|  |  | EnergySaving |
|  |  | Custom/Expert |
|  |  | Theater/Movie |
|  |  | Game |
|  |  | Sports |
|  |  | Graphics |
|  |  | FilmMaker |
|  |  | Vivid2/Dynamic2 |
|  |  | AI PQ |
|  |  | Dark |
|  |  | Bright |
|  |  | IQ |
|  |  | Disable |
|  | HDR10 | Repeat as SDR |
|  | HLG | Repeat as SDR |
|  | DV | Repeat as SDR |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tuner | Repeat as HDMI1 |
| IP | Repeat as HDMI1 |
| Composite | Repeat as HDMI1 |

##### WB Table
| Video Source | White Balance | Property | Value Range |
| --- | --- | --- | --- |
| HDMI1 | Cold White Balance Table | Red Gain | 0-2047 |
|  |  | Green Gain | 0-2047 |
|  |  | Blue Gain | 0-2047 |
|  |  | Red offset | (-1024) to (+1023) |
|  |  | Green offset | (-1024) to (+1023) |
|  |  | Blue offset | (-1024) to (+1023) |
|  | Warm White Balance Table | Repeat as Cold White Balance Table |
|  | Normal White Balance Table | Repeat as Cold White Balance Table |
|  | User White Balance Table | Repeat as Cold White Balance Table |
|  | Boost cold White Balance Table | Repeat as Cold White Balance Table |
|  | Boost warm White Balance Table | Repeat as Cold White Balance Table |
|  | Boost normal White Balance Table | Repeat as Cold White Balance Table |
|  | Boost user White Balance Table | Repeat as Cold White Balance Table |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tuner | Repeat as HDMI1 |
| IP | Repeat as HDMI1 |
| Composite | Repeat as HDMI1 |

##### Gamma Table
| Gamma | Index | Property | Value Range |
| --- | --- | --- | --- |
| Cold Gamma Table | 0 | Red Gain | 0-1023 |
|  |  | Green Gain | 0-1023 |
|  |  | Blue Gain | 0-1023 |
|  | 1 | Repeat as index 0 |
|  | 2 | Repeat as index 0 |
|  | . | |
|  | 254 | Repeat as index 0 |
|  | 255 | Repeat as index 0 |
| Warm Gamma Table | Repeat as Cold Gamma Table |
| Normal Gamma Table | Repeat as Cold Gamma Table |
| User Gamma Table | Repeat as Cold Gamma Table |
| Boost cold Gamma Table | Repeat as Cold Gamma Table |
| Boost warm Gamma Table | Repeat as Cold Gamma Table |
| Boost normal Gamma Table | Repeat as Cold Gamma Table |
| Boost user Gamma Table | Repeat as Cold Gamma Table |

##### TMAX Table
| TMAX | Value Range |
| --- | --- |
| Non Boost | 0 to 10000 |
| Boost | 0 to 10000 |
| Burst | 0 to 10000 |

### Threading Model

This interface is not required to be thread-safe. 
There are no constraints on thread creation or signal handling. The implementation may create internal threads, for example to monitor video events and deliver callbacks.

### Process Model

This interface is expected to support a single instantiation with a single process.

### Memory Model

The caller is responsible for allocating and cleaning up any memory used.

### Power Management Requirements

This interface is not required to participate in power management.

### Asynchronous Notification Model

This interface requires callback registration for video format, video resolution, video frame rate, video content and video source change notifications. Callbacks may be invoked from a HAL-internal thread. The caller's callback must return as quickly as possible and must not block.

### Blocking calls

APIs must not block indefinitely. An API may wait briefly for a driver or hardware operation to complete before returning.

### Internal Error Handling

All APIs must return errors synchronously as the return value.

### Persistence Model

Each vendor must provide a configuration file that defines:
   - Supported video formats
   - Supported video sources
   - Supported picture modes
   - Picture quality features and their supported contexts (picture modes, video formats and video sources)
The configuration file must be stored in the root filesystem and must be read-only. Vendors may choose the configuration file format that best suits their platform implementation.

## Non-functional requirements

The following non-functional requirements must be supported by the TV Settings `HAL` component:

### Logging and debugging requirements

This interface is required to support DEBUG, INFO and ERROR messages. DEBUG logging must be disabled by default and enabled only when needed.

### Memory and performance requirements

This interface must not cause excessive memory or `CPU` utilization.

### Quality Control

- Static analysis is required for this interface; the preferred tool is Coverity.
- A zero-warning policy applies to compilation. All warnings must be treated as errors.
- The use of memory analysis tools such as Valgrind is encouraged to identify leaks and memory corruption.
- `HAL` tests will endeavour to create worst-case scenarios to assist investigations.
- Copyright validation is required to be performed, e.g.: `Black duck`, `FossID`.
- Improvements by any party to the testing suite are required to be fed back.

### Licensing

This interface is expected to be released under the Apache License 2.0.

### Build Requirements

TV Settings `HAL` source code must build into a shared library named `libtvsettings-hal.so`.
  
### Variability Management

Any changes in the `APIs` must be reviewed and approved by component architects.

### Platform or Product Customization

Product or platform-specific requirements are handled in the vendor-specific configuration file.

## Interface API Documentation

`API` documentation is provided by Doxygen, generated from the header files.

### Theory of operation and key concepts

This interface handles the following picture quality settings:

- Initialization and termination of the TV Settings HAL
- Picture mode, including the picture mode associated with each video source and video format
- Brightness, contrast, hue, saturation and sharpness
- Color temperature, 2-point white balance, custom 2-point white balance, multi-point white balance, and per-source RGB gain and RGB post-offset
- Backlight value, backlight mode, backlight fade, dimming mode, local dimming level and backlight dimming level
- Aspect ratio and low latency state
- Dynamic contrast and dynamic gamma
- Precision detail, SDR gamma and local contrast enhancement
- MPEG noise reduction, digital noise reduction, AI super resolution and MEMC
- CMS hue, saturation and luma tuning, and CMS state control
- Dolby Vision end-user calibration, Dolby Vision TMAX and Dolby modes (Dolby Vision, and HDR10/HLG on Dolby VS12 platforms)
- Queries for the current video source, video format, video resolution and video frame rate
- Notifications for video source, video format, video resolution, video frame rate and video content changes
- Capability queries for supported ranges, options and configuration contexts of each feature, and for supported video sources, video formats, video resolutions and video frame rates
- Retrieval of PQ parameter values from the override and default picture profile databases, including default picture modes, default 2-point white balance and default Dolby Vision calibration values

This interface also manages the following platform-specific picture quality settings:

- White balance calibration mode, gamma table calibration, gamma targets and the maximum gamma/white balance gain value
- Gamma, gray and RGB pattern controls for factory calibration
- Enabling or disabling the gamma, white balance, dynamic contrast, local contrast, local dimming and LDIM pixel compensation modules
- LDIM test and diagnostic controls, including the LDIM sequence test, backlight test mode, backlight open-circuit and LDIM zone short-circuit status, and the number of dimming zones

### Public API Coverage

The public interface in `include/tvSettings.h` is organized into functional API groups. Unless specified otherwise, `Set*` updates active runtime values, `Get*` reads current runtime values, and `Save*` persists values to the override picture profile database for a context. Capability APIs report supported ranges and options. Context-aware `*Caps` APIs also report the supported contexts through `tvContextCaps_t` where applicable. `Set*` and `Get*` APIs that do not take source, picture mode and format arguments operate on the current context, that is, the current video source, the current video format and the picture mode associated with them.

#### Method–Description Table

| Method | Description |
|---|---|
| `TvInit()` | Initializes the TV Settings HAL |
| `TvTerm()` | Deinitializes the TV Settings HAL |
| `RegisterVideoFormatChangeCB()` | Registers the video format change callback |
| `RegisterVideoSourceChangeCB()` | Registers the video source change callback |
| `RegisterVideoContentChangeCB()` | Registers the video content (FMM) change callback |
| `RegisterVideoResolutionChangeCB()` | Registers the video resolution change callback |
| `RegisterVideoFrameRateChangeCB()` | Registers the video frame rate change callback |
| `GetTVSupportedVideoFormats()` | Gets the video formats supported by the system |
| `GetCurrentVideoFormat()` | Gets the current video format |
| `GetCurrentVideoResolution()` | Gets the current video resolution |
| `GetCurrentVideoFrameRate()` | Gets the current video frame rate |
| `GetCurrentVideoSource()` | Gets the currently selected video source |
| `GetTVSupportedVideoSources()` | Gets the video sources supported in the capabilities |
| `GetBacklightCaps()` | Gets the supported backlight range and configuration contexts based on the capabilities |
| `GetBacklight()` | Gets the backlight value for the current picture mode, video format and video source |
| `SetBacklight()` | Sets the backlight value for the current picture mode, video format and video source |
| `SaveBacklight()` | Saves the backlight value for a specified picture mode, video format and video source |
| `SetBacklightFade()` | Sets the backlight fade settings |
| `GetCurrentBacklightFade()` | Gets the current backlight fade settings |
| `GetSupportedBacklightModes()` | Gets the backlight modes supported in the capabilities |
| `GetCurrentBacklightMode()` | Gets the backlight mode for the current picture mode, video format and video source |
| `SetCurrentBacklightMode()` | Sets the backlight mode for the current picture mode, video format and video source |
| `GetTVSupportedDimmingModes()` | Gets the backlight dimming modes supported in the capabilities |
| `SetTVDimmingMode()` | Sets the backlight dimming mode for the current picture mode, video format and video source |
| `GetTVDimmingMode()` | Gets the backlight dimming mode for the current picture mode, video format and video source |
| `SaveTVDimmingMode()` | Saves the backlight dimming mode for a specified picture mode, video format and video source |
| `GetTVDimmingModeCaps()` | Gets the supported dimming modes and configuration contexts based on the capabilities |
| `SetLocalDimmingLevel()` | Sets the local dimming level for the current picture mode, video format and video source |
| `GetLocalDimmingLevel()` | Gets the local dimming level for the current picture mode, video format and video source |
| `SaveLocalDimmingLevel()` | Saves the local dimming level for a specified picture mode, video format and video source |
| `GetBrightnessCaps()` | Gets the supported brightness range and configuration contexts based on the capabilities |
| `SetBrightness()` | Sets the brightness value for the current picture mode, video format and video source |
| `GetBrightness()` | Gets the brightness value for the current picture mode, video format and video source |
| `SaveBrightness()` | Saves the brightness value for a specified picture mode, video format and video source |
| `GetContrastCaps()` | Gets the supported contrast range and configuration contexts based on the capabilities |
| `SetContrast()` | Sets the contrast value for the current picture mode, video format and video source |
| `GetContrast()` | Gets the contrast value for the current picture mode, video format and video source |
| `SaveContrast()` | Saves the contrast value for a specified picture mode, video format and video source |
| `SetSharpness()` | Sets the sharpness value for the current picture mode, video format and video source |
| `GetSharpnessCaps()` | Gets the supported sharpness range and configuration contexts based on the capabilities |
| `GetSharpness()` | Gets the sharpness value for the current picture mode, video format and video source |
| `SaveSharpness()` | Saves the sharpness value for a specified picture mode, video format and video source |
| `SetSaturation()` | Sets the saturation value for the current picture mode, video format and video source |
| `GetSaturation()` | Gets the saturation value for the current picture mode, video format and video source |
| `GetSaturationCaps()` | Gets the supported saturation range and configuration contexts based on the capabilities |
| `SaveSaturation()` | Saves the saturation value for a specified picture mode, video format and video source |
| `SetHue()` | Sets the hue value for the current picture mode, video format and video source |
| `GetHueCaps()` | Gets the supported hue range and configuration contexts based on the capabilities |
| `GetHue()` | Gets the hue value for the current picture mode, video format and video source |
| `SaveHue()` | Saves the hue value for a specified picture mode, video format and video source |
| `SetColorTemperature()` | Sets the color temperature for the current picture mode, video format and video source |
| `GetColorTemperature()` | Gets the color temperature for the current picture mode, video format and video source |
| `GetColorTemperatureCaps()` | Gets the supported color temperatures and configuration contexts based on the capabilities |
| `SaveColorTemperature()` | Saves the color temperature value for a specified picture mode, video format and video source |
| `SetAspectRatio()` | Sets the aspect ratio for the current picture mode, video format and video source |
| `GetAspectRatio()` | Gets the aspect ratio for the current picture mode, video format and video source |
| `SaveAspectRatio()` | Saves the aspect ratio value for a specified picture mode, video format and video source |
| `GetAspectRatioCaps()` | Gets the supported aspect ratio modes and configuration contexts based on the capabilities |
| `SetLowLatencyState()` | Sets the low latency state for the current picture mode, video format and video source |
| `GetLowLatencyState()` | Gets the low latency state for the current picture mode, video format and video source |
| `SaveLowLatencyState()` | Saves the low latency state for a specified picture mode, video format and video source  |
| `GetLowLatencyStateCaps()` | Gets the supported low latency state range and configuration contexts based on the capabilities |
| `SetDynamicContrast()` | Enables or disables dynamic contrast |
| `GetDynamicContrast()` | Gets the current dynamic contrast state |
| `SetDynamicGamma()` | Sets and saves the dynamic gamma |
| `GetDynamicGamma()` | Gets the current dynamic gamma |
| `GetTVSupportedDolbyVisionModes()` | Gets the Dolby Vision modes supported in the capabilities |
| `SetTVDolbyVisionMode()` | Sets the Dolby Vision mode for the current picture mode, video format and video source |
| `GetTVDolbyVisionMode()` | Gets the Dolby Vision mode for the current picture mode, video format and video source |
| `SaveTVDolbyVisionMode()` | Saves the Dolby Vision mode for a specified picture mode, video format and video source |
| `GetTVDolbyVisionModeCaps()` | Gets the supported Dolby Vision modes and configuration contexts based on the capabilities |
| `GetTVSupportedPictureModes()` | Gets the picture modes supported in the capabilities |
| `GetTVPictureMode()` | Gets the picture mode for the current video format and video source |
| `SetTVPictureMode()` | Sets the picture mode for the current video format and video source |
| `SaveSourcePictureMode()` | Saves the picture mode for a specified video format and video source |
| `GetTVPictureModeCaps()` | Gets the supported picture modes and configuration contexts based on the capabilities |
| `SetColorTemp_Rgain_onSource()` | Sets or saves the red gain value for a specific color temperature and source |
| `GetColorTemp_Rgain_onSource()` | Gets the current red gain value for a specific color temperature and source |
| `SetColorTemp_Ggain_onSource()` | Sets or saves the green gain value for a specific color temperature and source |
| `GetColorTemp_Ggain_onSource()` | Gets the current green gain value for a specific color temperature and source |
| `SetColorTemp_Bgain_onSource()` | Sets or saves the blue gain value for a specific color temperature and source |
| `GetColorTemp_Bgain_onSource()` | Gets the current blue gain value for a specific color temperature and source |
| `SetColorTemp_R_post_offset_onSource()` | Sets or saves the red post-offset value for a specific color temperature and source |
| `GetColorTemp_R_post_offset_onSource()` | Gets the current red post-offset value for a specific color temperature and source |
| `SetColorTemp_G_post_offset_onSource()` | Sets or saves the green post-offset value for a specific color temperature and source |
| `GetColorTemp_G_post_offset_onSource()` | Gets the current green post-offset value for a specific color temperature and source |
| `SetColorTemp_B_post_offset_onSource()` | Sets or saves the blue post-offset value for a specific color temperature and source |
| `GetColorTemp_B_post_offset_onSource()` | Gets the current blue post-offset value for a specific color temperature and source |
| `EnableWBCalibrationMode()` | Enables or disables the white balance calibration mode |
| `GetCurrentWBCalibrationMode()` | Gets the current white balance calibration mode |
| `SetGammaTable()` | Applies calibrated gamma values to the gamma hardware for the currently selected color temperature |
| `GetDefaultGammaTable()` | Gets the default gamma values for a color temperature from the picture profile database |
| `GetGammaTable()` | Gets the current calibrated gamma values from the gamma hardware for the currently selected color temperature |
| `SaveGammaTable()` | Saves the calibrated gamma values for a color temperature |
| `SetDvTmaxValue()` | Sets the calibrated Dolby Vision TMAX parameter in the Dolby Vision core |
| `GetDvTmaxValue()` | Gets the current Dolby Vision TMAX parameter from the Dolby Vision core |
| `SaveDvTmaxValue()` | Saves the Dolby Vision TMAX parameter for a local dimming level |
| `GetSupportedComponentColor()` | Gets the CMS component colors supported in the capabilities |
| `SetCurrentComponentSaturation()` | Sets the CMS saturation value of a component color for the current picture mode, video format and video source |
| `GetCurrentComponentSaturation()` | Gets the CMS saturation value of a component color for the current picture mode, video format and video source |
| `SetCurrentComponentHue()` | Sets the CMS hue value of a component color for the current picture mode, video format and video source |
| `GetCurrentComponentHue()` | Gets the CMS hue value of a component color for the current picture mode, video format and video source |
| `SetCurrentComponentLuma()` | Sets the CMS luma value of a component color for the current picture mode, video format and video source |
| `GetCurrentComponentLuma()` | Gets the CMS luma value of a component color for the current picture mode, video format and video source |
| `SaveCMS()` | Saves a CMS value for a specified picture mode, video format and video source |
| `SetCMSState()` | Sets and saves the CMS state |
| `GetCMSState()` | Gets the CMS state |
| `GetDefaultPQParams()` | Gets a default PQ parameter value from the default picture profile database |
| `GetDefaultPQMode()` | Gets the default picture mode for a video source and video format |
| `GetPQParams()` | Gets a PQ parameter value from the override picture profile database |
| `GetMaxGainValue()` | Gets the maximum gamma/white balance gain value |
| `EnableGammaMode()` | Enables or disables the gamma module |
| `SetGammaPattern()` | Sets the gamma pattern |
| `GetTVGammaTarget()` | Gets the target x and y coordinates of the panel gamma for a color temperature |
| `SetGammaPatternMode()` | Sets the gamma pattern mode |
| `SetRGBPattern()` | Sets the RGB values of the RGB pattern |
| `GetRGBPattern()` | Gets the current RGB values of the RGB pattern |
| `SetGrayPattern()` | Sets the gray pattern value |
| `GetGrayPattern()` | Gets the current gray pattern value |
| `GetOpenCircuitStatus()` | Gets the current open circuit status of the backlight hardware |
| `EnableLDIMPixelCompensation()` | Enables or disables the pixel compensation block |
| `EnableLDIM()` | Enables or disables the local dimming module |
| `StartLDIMSequenceTest()` | Starts the local dimming sequence test |
| `SetBacklightTestMode()` | Enables or disables the backlight test mode |
| `EnableWhiteBalance()` | Enables or disables the white balance module |
| `EnableDynamicContrast()` | Enables or disables the dynamic contrast module |
| `EnableLocalContrast()` | Enables or disables the local contrast module |
| `GetLdimZoneShortCircuitStatus()` | Triggers short-circuit detection and returns the status |
| `GetNumberOfDimmingZones()` | Retrieves the number of dimming zones supported by the platform |
| `SetCustom2PointWhiteBalance()` | Sets the custom 2-point white balance value for a given color and control for the current picture mode, video format and video source |
| `GetCustom2PointWhiteBalance()` | Gets the custom 2-point white balance value for a given color and control for the current picture mode, video format and video source |
| `GetCustom2PointWhiteBalanceCaps()` | Gets the supported gain and offset ranges, colors, controls, and configuration contexts based on the capabilities |
| `SaveCustom2PointWhiteBalance()` | Saves the custom 2-point white balance value for a given color, control, picture mode, video source and video format |
| `GetPrecisionDetailCaps()` | Gets the supported precision detail range and configuration contexts based on the capabilities |
| `GetPrecisionDetail()` | Gets the precision detail setting for a specified picture mode, video format and video source |
| `SetPrecisionDetail()` | Sets the precision detail setting for a specified picture mode, video format and video source |
| `GetSdrGammaCaps()` | Gets the supported SDR gamma settings and configuration contexts based on the capabilities |
| `GetSdrGamma()` | Gets the SDR gamma setting for a specified picture mode and video source |
| `SetSdrGamma()` | Sets the SDR gamma setting for a specified picture mode and video source |
| `GetLocalContrastEnhancementCaps()` | Gets the supported local contrast enhancement range and configuration contexts based on the capabilities |
| `SetLocalContrastEnhancement()` | Sets the local contrast enhancement value for a specified picture mode, video format and video source |
| `GetLocalContrastEnhancement()` | Gets the local contrast enhancement value for a specified picture mode, video format and video source |
| `GetMPEGNoiseReductionCaps()` | Gets the supported MPEG noise reduction range and configuration contexts based on the capabilities |
| `SetMPEGNoiseReduction()` | Sets the MPEG noise reduction value for a specified picture mode, video format and video source |
| `GetMPEGNoiseReduction()` | Gets the MPEG noise reduction value for a specified picture mode, video format and video source |
| `GetDigitalNoiseReductionCaps()` | Gets the supported digital noise reduction range and configuration contexts based on the capabilities |
| `SetDigitalNoiseReduction()` | Sets the digital noise reduction value for a specified picture mode, video format and video source |
| `GetDigitalNoiseReduction()` | Gets the digital noise reduction value for a specified picture mode, video format and video source |
| `GetAISuperResolutionCaps()` | Gets the supported AI super resolution range and configuration contexts based on the capabilities |
| `SetAISuperResolution()` | Sets the AI super resolution value for a specified picture mode, video format and video source |
| `GetAISuperResolution()` | Gets the AI super resolution value for a specified picture mode, video format and video source |
| `GetMEMCCaps()` | Gets the supported MEMC range and configuration contexts based on the capabilities |
| `SetMEMC()` | Sets the MEMC value for a specified picture mode, video format and video source |
| `GetMEMC()` | Gets the MEMC value for a specified picture mode, video format and video source |
| `GetMultiPointWBCaps()` | Gets the supported multi-point white balance matrix range and configuration contexts based on the capabilities |
| `SetMultiPointWBMatrix()` | Sets the multi-point white balance red, green and blue values for the whole matrix |
| `GetMultiPointWBMatrix()` | Gets the multi-point white balance red, green and blue values for the whole matrix |
| `GetDVCalibrationCaps()` | Gets the supported Dolby Vision calibration value ranges, components, and configuration contexts based on the capabilities |
| `SetDVCalibration()` | Sets the Dolby Vision PQ calibration values for a specified picture mode, video format and video source |
| `GetDVCalibration()` | Gets the Dolby Vision PQ calibration values for a specified picture mode, video format and video source |
| `GetDVCalibrationDefault()` | Gets the default Dolby Vision PQ calibration values for a specified picture mode, video format and video source |
| `GetCMSCaps()` | Gets the supported CMS hue, saturation, and luma ranges, colors, components, and configuration contexts based on the capabilities |
| `GetVideoSourceCaps()` | Gets the supported video sources based on the capabilities |
| `GetVideoFrameRateCaps()` | Gets the supported video frame rates based on the capabilities |
| `GetVideoFormatCaps()` | Gets the supported video formats based on the capabilities |
| `GetVideoResolutionCaps()` | Gets the supported video resolutions based on the capabilities |
| `GetBacklightModeCaps()` | Gets the supported backlight modes and configuration contexts based on the capabilities |
| `SaveBacklightMode()` | Saves the backlight mode for a specified picture mode, video format and video source |
| `Set2PointWB()` | Sets the 2-point white balance value for a given color temperature, color and control for the current picture mode, video format and video source |
| `Get2PointWB()` | Gets the 2-point white balance value for a given color temperature, color and control for the current picture mode, video format and video source |
| `Get2PointWBCaps()` | Gets the supported gain and offset ranges, color temperatures, colors, controls, and configuration contexts based on the capabilities |
| `Save2PointWB()` | Saves the 2-point white balance value for a given color temperature, color, control, picture mode, video source and video format |
| `GetDefault2PointWB()` | Gets the default 2-point white balance value |
| `GetBacklightDimmingLevelCaps()` | Gets the supported backlight dimming level range and configuration contexts based on the capabilities |
| `SetBacklightDimmingLevel()` | Sets the backlight dimming level for a specified picture mode, video format and video source |
| `GetBacklightDimmingLevel()` | Gets the backlight dimming level for a specified picture mode, video format and video source |


### Diagrams

#### Operational Call Diagram
##### Init and Callback Sequence
```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    Caller->>HAL:TvInit()
    Note over HAL: Initialize the TV Setting HAL APIs
    HAL->>Driver: Allocates resources
    Driver-->>HAL:return
    HAL->>DPPDB: tvSettings_GetDefaultPQParams() Read default picture profile properties
    DPPDB-->>HAL:return
    HAL->>OPPDB: Copy default picture profile properties
    OPPDB-->>HAL:return
    HAL-->>Caller:return
    Caller->>HAL: SetTVPictureMode()
    Note over HAL: Set the default picture mode (Entertainment)
    HAL->>OPPDB: tvSettings_GetPQParams() Read associated picture properties
    OPPDB-->>HAL:return
    Note over HAL: Reload gamma and white balance if there is a color temperature value change.
    HAL->>OPPDB: Read associated Gamma and White balance
    OPPDB-->>HAL:return
    Note over HAL: Reload TMAX if there is an LDIM level change
    HAL->>OPPDB: Read associated TMAX value
    OPPDB-->>HAL:return
    Note over HAL: Apply the new picture properties, gamma, TMAX and white balance if they have changed.
    HAL->>Driver: Apply new picture properties
    Driver-->>HAL:return
    HAL->>OPPDB: Update the Picture mode association table
    Note over HAL: Associate new picture mode to current video format and current video source
    OPPDB-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: RegisterCallBack
    Note over HAL:RegisterCallBack for Format/Resolution/FrameRate/VideoContent/VideoSource Change
    HAL-->>Caller:return

    Driver-->>HAL:Notify on video format/framerate/resolution/videocontent/videosource change
    Note over HAL: Reload associated Picture mode and all associated picture properties if there is a video format or video source change.
    Note over HAL: Video source changes are notified to the caller
    HAL->>OPPDB: Read associated picture mode
    OPPDB-->>HAL:return
    HAL->>OPPDB: Read associated picture properties
    OPPDB-->>HAL:return
    Note over HAL: Reload gamma and white balance if there is a color temperature value change.
    HAL->>OPPDB: Read associated Gamma and White balance
    OPPDB-->>HAL:return
    Note over HAL: Reload TMAX if there is an LDIM level change
    HAL->>OPPDB: Read associated TMAX value
    OPPDB-->>HAL:return
    Note over HAL: Apply the new picture properties, gamma and white balance if they have changed.
    HAL->>Driver: Apply new picture properties
    Driver-->>HAL: return
    HAL-->>Caller:Notify on video format/framerate/resolution/content/source change
```

##### Set/Get/Save Picture Quality Parameter Sequence
```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    Caller->>HAL: tvSettings_SetMethods
    Note over HAL: APIs to set the Picture Quality Parameters
    HAL->>Driver:Sets the PQ Parameters
    Driver-->>HAL:return
    HAL->>OPPDB: Saves the new PQ Parameter
    OPPDB-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_GetMethods
    Note over HAL: APIs to get the PQ Parameters
    HAL->>Driver:Gets the PQ Parameters
    Driver-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_SaveMethods
    Note over HAL: APIs to save the Picture Quality Parameters
    HAL->>OPPDB:Save the PQ Parameters
    OPPDB-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_GetPQParam
    Note over HAL: APIs to get PQ param from override Picture Profile Database
    HAL->>OPPDB:Get the PQ Parameters
    OPPDB-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_GetDefaultPQParam
    Note over HAL: APIs to get Default PQ param from default Picture Profile Database
    HAL->>DPPDB:Get the PQ Parameters
    DPPDB-->>HAL:return
    HAL-->>Caller:return
```
<h5> LEGEND: </h5>

<h5>tvSettings_SetMethods:</h5>
SetBrightness(), SetContrast(), SetSaturation(), SetHue(), SetSharpness(), SetColorTemperature(), SetBacklight(), SetCurrentBacklightMode(), SetTVDimmingMode(), SetBacklightDimmingLevel(), SetAspectRatio(), SetLowLatencyState(), SetLocalDimmingLevel(),
SetTVDolbyVisionMode(), SetTVPictureMode(), SetCurrentComponentSaturation(), SetCurrentComponentHue(),
SetCurrentComponentLuma(), Set2PointWB(), SetCustom2PointWhiteBalance(), etc.

<h5>tvSettings_GetMethods:</h5> 
GetBrightness(), GetContrast(), GetSaturation(), GetHue(), GetSharpness(), GetColorTemperature(), GetBacklight(), GetBacklightDimmingLevel(), GetPQParams(), GetDefaultPQParams(), GetDefaultPQMode(), GetAspectRatio(), GetLowLatencyState(), GetLocalDimmingLevel(),
GetTVDolbyVisionMode(), GetTVPictureMode(), GetTVDimmingMode(), GetCurrentBacklightMode(), GetCurrentComponentSaturation(),
GetCurrentComponentHue(), GetCurrentComponentLuma(), Get2PointWB(), GetCustom2PointWhiteBalance(), etc.
 
<h5>tvSettings_SaveMethods :</h5> 
SaveBrightness(), SaveContrast(), SaveSaturation(), SaveHue(), SaveSharpness(), SaveColorTemperature(), SaveBacklight(), SaveBacklightMode(), SaveTVDimmingMode(), SaveLocalDimmingLevel(), SaveAspectRatio(), SaveLowLatencyState(), SaveTVDolbyVisionMode(),
SaveSourcePictureMode(), SaveCMS(), SaveCustom2PointWhiteBalance(), Save2PointWB(), etc.
  
<h5>RegisterCallback :</h5>
RegisterVideoFormatChangeCB(), RegisterVideoSourceChangeCB(), RegisterVideoContentChangeCB(), RegisterVideoResolutionChangeCB(), RegisterVideoFrameRateChangeCB(), etc.

##### Set With SaveOnly Flag Sequence

```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    alt saveOnly flag is 0
    Caller->>HAL: tvSettings_SetMethods
    Note over HAL: APIs to set the white balance values for a color temperature
    HAL->>Driver:Sets the values
    Driver-->>HAL:return
    HAL-->>Caller:return
    else saveOnly flag is 1
    Caller->>HAL: tvSettings_SetMethods
    Note over HAL: APIs to set the white balance values for a color temperature
    HAL->>OPPDB: Saves the new values
    OPPDB-->>HAL:return
    HAL-->>Caller:return
    end
```
<h5> LEGEND: </h5>

<h5>tvSettings_SetMethods:</h5>
SetColorTemp_Rgain_onSource(), SetColorTemp_Ggain_onSource(), SetColorTemp_Bgain_onSource(), SetColorTemp_R_post_offset_onSource(), SetColorTemp_G_post_offset_onSource(), SetColorTemp_B_post_offset_onSource()

##### Gamma/TMAX Sequence (Set and Save)

```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    Caller->>HAL: tvSettings_SetMethods_GammaTable
    Note over HAL: APIs to set the gamma/TMAX values
    HAL->>Driver:Sets the values
    Driver-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_SaveMethods_GammaTable
    Note over HAL: APIs to save the gamma/TMAX values
    HAL->>OPPDB: Saves the new values
    OPPDB-->>HAL:return
    HAL-->>Caller:return
```
<h5> LEGEND: </h5>

<h5>tvSettings_SetMethods:</h5>
SetGammaTable(), SetDvTmaxValue()
 
<h5>tvSettings_SaveMethods :</h5> 
SaveGammaTable(), SaveDvTmaxValue()

##### Terminate Sequence
```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    Caller ->>HAL:TvTerm()
    HAL ->> Driver: Releases all resources allocated during TvInit()
    Driver-->>HAL:return
    HAL-->>Caller:return
```

#### Functional Diagram

```mermaid
stateDiagram-v2
    [*] --> ClosedState
    ClosedState --> OpenState: TvInit() - Initialize picture quality parameters
    OpenState --> ControlState: Set/Get PQ params
    ControlState --> Validate: Receive success/failure response from driver
    Validate --> OpenState
    OpenState --> MonitorState: Watch for events
    MonitorState --> NotifyState: Notify events
    NotifyState --> MonitorState
```
