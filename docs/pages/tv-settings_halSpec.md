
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

- `CPU` - Central Processing Unit
- `HAL` - Hardware Abstraction layer
- `PQ`  - Picture Quality
- `SOC` - System on chip
- `OEM` - Original Equipment Manufacturer
- `ALS` - Auto Light Sensor
- `API` - Application Programming Interface
- `DV`  - Dolby Vision
- `CMS` - Colorspace Management System
- `TMAX`- Temperature MAX
- `SRD` - Standard Dynamic Range
- `HDR` - High Dynamic Range
- `HLG` - Hybrid Log Gamma
- `UHD` - Ultra High Definition
- `LDIM`- Local Dimming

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

The caller must initialize the `APIs` with picture quality modes for specific platforms and initiates communication with picture quality drivers. The standard/default values shall be maintained in default Picture profile database and any modified values for these parameters using TV Settings HAL APIs will be maintained in override Picture profile database. HAL shall be responsible to store these Picture profile data into the database.
Picture profile database will have 5 types of tables:
1. Picture property table to maintain all picture properties for a given picture mode, video format and video source
2. Picture mode association table maintain the association of a given video source and video format to a picture mode
3. If input source, picture mode, and video format are not already set or specified, they will default to "IP source," "Entertainment," and "SDR," respectively. However, if the caller attempts to change parameters that rely on these values, they will be acted upon default values accordingly.
4. White balance table for every color temperature and video source to maintain WB calibrated values
5. Gamma table for every color temperature to maintain the gamma calibrated values.
6. TMAX table for every local dimming level to maintain the TMAX value

- Platform-specific TV picture configuration capabilities are defined in configuration files.
- Example configuration files are available in the config directory.
- These files describe the picture quality features and their capabilities supported by the platform. The Capability APIs, such as GetBacklightCaps(), GetBrightnessCaps() etc., use this configuration to report the platform's capabilities at runtime.
- Callers must initialise the TV Settings HAL using TvInit(). This function initialises the default picture property database. The SoC vendor defines these default parameters based on the target platform's capabilities.
- On every bootup the default picture profile database will be copied to override picture profile database.
  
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
|  |  |  | Dolbymode |
|  |  |  | AspectRatio |
|  |  |  | Colortemperature |
|  |  |  | Dimming Mode |
|  |  |  | Local Dimming |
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
|  |  |  | Custom WhiteBalance Gain RED |
|  |  |  | Custom WhiteBalance Gain GREEN |
|  |  |  | Custom WhiteBalance Gain BLUE |
|  |  |  | Custom WhiteBalance Offset RED |
|  |  |  | Custom WhiteBalance Offset GREEN |
|  |  |  | Custom WhiteBalance Offset BLUE |
|  |  | Theater/Movie | Repeat as standard |
|  |  | FilmMaker | Repeat as standard |
|  |  | Sports | Repeat as standard |
|  |  | Game | Repeat as standard |
|  |  | Custom/Expert | Repeat as standard |
|  |  | EnergySaving | Repeat as standard |
|  |  | Vivid | Repeat as standard |
|  |  | Graphics | Repeat as standard |
|  | HDR10 | Repeat as SDR |
|  | HLG | Repeat as SDR |
|  | DV | Repeat as SDR |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tunner | Repeat as HDMI1 |
| IP | Repeat as HDMI1 |
| Composite | Repeat as HDMI1 |

Note: Currently Dolby mode is treated as a picture property and not a picture mode. In future Dolby mode might be treated as picture mode. Values of index in pq_capabilites.ini are mapped to enum values in tvTypes.h

##### Picture Association Table
| Video Source | Video Format | Picture Mode |
| --- | --- | --- |
| HDMI1 | SDR | Standard/Entertainment |
|  |  | Theater/Movie |
|  |  | FilmMaker |
|  |  | Sports |
|  |  | Game |
|  |  | Custom/Expert |
|  |  | EnergySaving |
|  |  | Vivid |
|  |  | Graphics |
|  | HDR10 | Repeat as SDR |
|  | HLG | Repeat as SDR |
|  | DV | Repeat as SDR |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tunner | Repeat as HDMI1 |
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
|  | Bost warm White Balance Table | Repeat as Cold White Balance Table |
|  | Boost normal White Balance Table | Repeat as Cold White Balance Table |
|  | Boost user White Balance Table | Repeat as Cold White Balance Table |
| HDMI2 | Repeat as HDMI1 |
| HDMI3 | Repeat as HDMI1 |
| Tunner | Repeat as HDMI1 |
| IP | Repeat as HDMI1 |
| Composite | Repeat as HDMI1 |

##### Gamma Table
| Gamma | Index | Property | Value Range |
| --- | --- | --- | --- |
| Cold Gamma Table | 0 | Red Gain | 0-1023 |
|  |  | Green Gain | 0-1023 |
|  |  | Blue Gain | 0-1023 |
|  | 1 | Repeat as 0 |
|  | 2 | Repeat as 0 |
|  | . | |
|  | 254 | Repeat as 0 |
|  | 255 | Repeat as 0 |
| Warm Gamma Table |Repeat as Cold Gamma Table |
| Normal Gamma Table | Repeat as Cold Gamma Table |
| User Gamma Table | Repeat as Cold Gamma Table |
| Boorst cold Gamma Table | Repeat as Cold Gamma Table |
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

This interface is not required to be thread safe. 
There are no constraints on thread creation or signal handling. 

### Process Model

This interface is expected to support a single instantiation with a single process.

### Memory Model

The caller is responsible for allocating and cleaning up any memory used.

### Power Management Requirements

This interface is not required to participate in power management.

### Asynchronous Notification Model

This interface requires callback notification registration for VideoFormatChange, VideoResolutionChange, VideoFrameRateChange, VideoContentChange, VideoSourceChange. The caller must return the callback context as fast as possible and will not block.

### Blocking calls

This interface is required to have no blocking calls.

### Internal Error Handling

All `APIs` must return error synchronously as return argument.

### Persistence Model

Each vendor must provide a configuration file that defines:
   - Supported video formats
   - Supported video sources
   - Supported picture modes
   - Picture quality features with Context-specific picture modes, video formats, and video sources.
The configuration file must be stored in the root filesystem and must be read-only. Vendors may select the configuration file format that best suits their platform implementation.

## Non-functional requirements

Following non-functional requirement must be supported by the TV Settings `HAL` component:

### Logging and debugging requirements

This interface is required to support DEBUG, INFO and ERROR messages. DEBUG is required to be disabled by default and enabled when needed.

### Memory and performance requirements

This interface is required  to not cause excessive memory and `CPU` utilization.

### Quality Control

- This interface is required to perform static analysis, our preferred tool is Coverity.
- Have a zero-warning policy with regards to compiling. All warnings must be treated as errors.
- Use of memory analysis tools like Valgrind are encouraged to identify leaks/corruptions.
- `HAL` Tests will endeavour to create worst case scenarios to assist investigations.
- Copyright validation is required to be performed, e.g.: `Black duck`, `FossID`.
- Improvements by any party to the testing suite are required to be fed back.

### Licensing

This interface is expected to get released under the Apache License 2.0.

### Build Requirements

TV Settings `HAL` source code must build into a shared library and must be named as `libtvsettings-hal.so`.
  
### Variability Management

Any changes in the `APIs` must be reviewed and approved by component architects.

### Platform or Product Customization

Product or platform specification requirements will be handled in vendor specific config file.

## Interface API Documentation

`API` documentation will be provided by Doxygen which will be generated from the header file(s).

### Theory of operation and key concepts

This interface handles various functionalities/requests related to Picture Quality settings :

- Brightness, Contrast, Hue, Saturation, and Sharpness
- PictureMode
- Color Temperature, 2-point white balance, Custom 2-Point White Balance, multi-point white balance, RGB Gain and RGB Post-Offset
- Backlight value, Backlight mode, Dimming mode, Local Dimming Level, and Backlight Dimming Level
- Aspect Ratio and Low Latency state
- Precision Detail, SDR Gamma, Local Contrast Enhancement
- MPEG Noise Reduction, Digital Noise Reduction, AI Super Resolution, and MEMC
- CMS tuning and state control
- DV end-user calibration, Dolby Vision TMAX and Dolby Vision Mode

- Notify Video Source, Video Format, Video Resolution, Video FrameRate and Video Content Change

There are other platform specific Picture Quality settings that can be managed by this interface :

- LDIM test and diagnostics controls
- Gamma/Gray/RGB pattern controls for factory calibration

### Public API Coverage

The public interface in `include/tvSettings.h` is organized into functional API groups. Unless specified otherwise, `Set*` updates active runtime values, `Get*` reads current runtime values, and `Save*` persists values to the override picture profile database for a context. Capability APIs report supported ranges/options. Context-aware `*Caps` APIs additionally report supported contexts via `tvContextCaps_t` when applicable.

#### Method–Description Table

| Method | Description |
|---|---|
| `TvInit()` | Initialises TV Settings HAL |
| `TvTerm()` | De-initialises TV Settings HAL |
| `RegisterVideoFormatChangeCB()` | Registers the video format change callback |
| `RegisterVideoSourceChangeCB()` | Registers the Video source change callback |
| `RegisterVideoContentChangeCB()` | Registers the VideoContent FMM change callback |
| `RegisterVideoResolutionChangeCB()` | Registers the Video resolution change callback |
| `RegisterVideoFrameRateChangeCB()` | Registers the Video framerate change callback |
| `GetTVSupportedVideoFormats()` | Gets supported video formats of the system |
| `GetCurrentVideoFormat()` | Gets the current video format |
| `GetCurrentVideoResolution()` | Gets the current video resolution |
| `GetCurrentVideoFrameRate()` | Gets the current video framerate |
| `GetCurrentVideoSource()` | Gets the current video source selected |
| `GetTVSupportedVideoSources()` | Gets the supported video sources in capabilities |
| `GetBacklightCaps()` | Gets the supported backlight range and configuration contexts based on the capabilities |
| `GetBacklight()` | Gets the backlight value for a specified picture mode, video format and video source |
| `SetBacklight()` | Sets the backlight value for a specified given picture mode, video format and video source |
| `SaveBacklight()` | Saves the backlight value for a specified picture mode, video format and video source |
| `SetBacklightFade()` | Sets the backlight fade settings |
| `GetCurrentBacklightFade()` | Gets the backlight fade settings |
| `GetSupportedBacklightModes()` | Gets the supported backlight modes in capabilities |
| `GetCurrentBacklightMode()` | Gets the current blacklight mode for a specified picture mode, video format and video source |
| `SetCurrentBacklightMode()` | Sets the backlight mode for a specified picture mode, video format and video source |
| `GetTVSupportedDimmingModes()` | Gets the supported backlight dimming modes in capabilities |
| `SetTVDimmingMode()` | Sets the backlight dimming mode for a specified picture mode, video format and video source |
| `GetTVDimmingMode()` | Gets the backlight dimming mode for a specified picture mode, video format and video source |
| `SaveTVDimmingMode()` | Saves the backlight dimming mode for a specified picture mode, video format and video source |
| `GetTVDimmingModeCaps()` | Gets the supported dimming modes and configuration contexts based on the capabilities |
| `SetLocalDimmingLevel()` | Sets the local dimming level for a specified picture mode, video format and video source |
| `GetLocalDimmingLevel()` | Gets the current dimming level for a specified picture mode, video format and video source |
| `SaveLocalDimmingLevel()` | Saves the local dimming level for a specified picture mode, video format and video source |
| `GetBrightnessCaps()` | Gets the supported brightness range and configuration contexts based on the capabilities |
| `SetBrightness()` | Sets the brightness value for a specified picture mode, video format and video source |
| `GetBrightness()` | Gets the current brightness value for a specified picture mode, video format and video source |
| `SaveBrightness()` | Saves the brightness value for a specified picture mode, video format and video source |
| `GetContrastCaps()` | Gets the supported contrast range and configuration contexts based on the capabilities |
| `SetContrast()` | Sets the contrast value for a specified picture mode, video format and video source |
| `GetContrast()` | Gets the current contrast value for a specified picture mode, video format and video source |
| `SaveContrast()` | Saves the contrast value for a specified picture mode, video format and video source |
| `SetSharpness()` | Sets the sharpness value for a specified picture mode, video format and video source |
| `GetSharpnessCaps()` | Gets the supported sharpness range and configuration contexts based on the capabilities |
| `GetSharpness()` | Gets the current sharpness value for a specified picture mode, video format and video source |
| `SaveSharpness()` | Saves the sharpness value for a specified picture mode, video format and video source |
| `SetSaturation()` | Sets the saturation value for a specified picture mode, video format and video source |
| `GetSaturation()` | Gets the current saturation value for a specified picture mode, video format and video source |
| `GetSaturationCaps()` | Gets the supported saturation range and configuration contexts based on the capabilities |
| `SaveSaturation()` | Saves the saturation value for a specified picture mode, video format and video source |
| `SetHue()` | Sets the hue value for a specified picture mode, video format and video source |
| `GetHueCaps()` | Gets the supported hue range and configuration contexts based on the capabilities |
| `GetHue()` | Gets the current hue value for a specified picture mode, video format and video source |
| `SaveHue()` | Saves the hue value for a specified picture mode, video format and video source |
| `SetColorTemperature()` | Sets the color temperature for a specified picture mode, video format and video source |
| `GetColorTemperature()` | Gets the current color temperature for a specified picture mode, video format and video source |
| `GetColorTemperatureCaps()` | Gets the supported color temperature and configuration contexts based on the capabilities |
| `SaveColorTemperature()` | Saves the color temperature value for a specified picture mode, video format and video source |
| `SetAspectRatio()` | Sets the aspect ratio for a specified picture mode, video format and video source |
| `GetAspectRatio()` | Gets the current aspect ratio for a specified picture mode, video format and video source |
| `SaveAspectRatio()` | Saves the aspect ratio value for a specified picture mode, video format and video source |
| `GetAspectRatioCaps()` | Gets the supported aspect ratio modes and configuration contexts based on the capabilities |
| `SetLowLatencyState()` | Sets the low latency state for a specified picture mode, video format and video source |
| `GetLowLatencyState()` | Gets the current low latency state for a specified picture mode, video format and video source |
| `SaveLowLatencyState()` | Saves the low latency state for a specified picture mode, video format and video source  |
| `GetLowLatencyStateCaps()` | Gets the supported low latency range and configuration contexts based on the capabilities |
| `SetDynamicContrast()` | Sets the dynamic contrast |
| `GetDynamicContrast()` | Gets the current Dynamic contrast mode |
| `SetDynamicGamma()` | Sets and saves the dynamic gamma |
| `GetDynamicGamma()` | Gets the current dynamic gamma |
| `GetTVSupportedDolbyVisionModes()` | Gets the supported DV modes in capabilites |
| `SetTVDolbyVisionMode()` | Sets dolby vision mode for a specified picture mode, video format and video source |
| `GetTVDolbyVisionMode()` | Gets the current current dolby vision mode for a specified picture mode, video format and video source |
| `SaveTVDolbyVisionMode()` | Saves the dolby mode value for a specified picture mode, video format and video source |
| `GetTVDolbyVisionModeCaps()` | Gets the supported Dolby Vision modes and configuration contexts based on the capabilities |
| `GetTVSupportedPictureModes()` | Gets the supported picture modes in capabilites |
| `GetTVPictureMode()` | Gets the current selected picture Mode for a specified video format and video source |
| `SetTVPictureMode()` | Sets the Picture Mode for a specified video format and video source |
| `SaveSourcePictureMode()` | Saves the picture mode for a specified  video format and video source |
| `GetTVPictureModeCaps()` | Gets the supported picture modes and configuration contexts based on the capabilities |
| `SetColorTemp_Rgain_onSource()` | Sets or saves the rgain value for a specfic color temperature and source |
| `GetColorTemp_Rgain_onSource()` | Gets the current rgain value for a specfic color temperature and source |
| `SetColorTemp_Ggain_onSource()` | Sets or saves the ggain value for a specfic color temperature and source |
| `GetColorTemp_Ggain_onSource()` | Gets the current ggain value for a specfic color temperature and source |
| `SetColorTemp_Bgain_onSource()` | Sets or saves the bgain value for a specfic color temperature and source |
| `GetColorTemp_Bgain_onSource()` | Gets the current bgain value for a specfic color temperature and source |
| `SetColorTemp_R_post_offset_onSource()` | Sets or saves the rpostoffset value for a specfic color temperature and source |
| `GetColorTemp_R_post_offset_onSource()` | Gets the current rpostoffset value for a specfic color temperature and source |
| `SetColorTemp_G_post_offset_onSource()` | Sets or saves the gpostoffset value for a specfic color temperature and source |
| `GetColorTemp_G_post_offset_onSource()` | Gets the current gpostoffset value for a specfic color temperature and source |
| `SetColorTemp_B_post_offset_onSource()` | Sets or saves the bpostoffset value for a specfic color temperature and source |
| `GetColorTemp_B_post_offset_onSource()` | Gets the current bpostoffset value for a specfic color temperature and source |
| `EnableWBCalibrationMode()` | Enables / disables the WB mode |
| `GetCurrentWBCalibrationMode()` | Gets the current WB mode |
| `SetGammaTable()` | Sets the gamma calibrated values to gamma HW for current selected colour temperature |
| `GetDefaultGammaTable()` | Gets the default gamma values from picture profile database |
| `GetGammaTable()` | Gets the current gamma calibrated values from gamma HW for current selected colour temperature |
| `SaveGammaTable()` | Saves the gamma calibrated values |
| `SetDvTmaxValue()` | Sets the calibrated Dolby vision TMAX paramaeter in the Dolby vision core |
| `GetDvTmaxValue()` | Gets the current Dolby vision TMAX paramaeter from the Dolby vision core |
| `SaveDvTmaxValue()` | Saves the Dolby vision TMAX paramaeter |
| `GetSupportedComponentColor()` | Gets the supported Component colors in capabilities |
| `SetCurrentComponentSaturation()` | Sets the current component saturation value for a specified picture mode, video format and video source |
| `GetCurrentComponentSaturation()` | Gets current component saturation value for a specified picture mode, video format and video source |
| `SetCurrentComponentHue()` | Sets the current component hue value for a specified picture mode, video format and video source |
| `GetCurrentComponentHue()` | Gets current component hue value for a specified picture mode, video format and video source |
| `SetCurrentComponentLuma()` | Sets the current component luma value for a specified picture mode, video format and video source |
| `GetCurrentComponentLuma()` | Gets the current component luma value for a specified picture mode, video format and video source |
| `SaveCMS()` | Save the CMS value for a specified picture mode, video format and video source |
| `SetCMSState()` | Sets and save's the CMS state |
| `GetCMSState()` | Gets the CMS state |
| `GetDefaultPQParams()` | Gets the default PQ Setting parameters |
| `GetDefaultPQMode()` | Gets the default PQ mode |
| `GetPQParams()` | Gets the PQ Setting parameters |
| `GetMaxGainValue()` | Gets the max gamma/whitebalance gain value |
| `EnableGammaMode()` | Enables or disables gamma module |
| `SetGammaPattern()` | Sets the gamma pattern |
| `GetTVGammaTarget()` | Gets the target x and y coordinates for the panel gamma. |
| `SetGammaPatternMode()` | Sets the gamma pattern mode |
| `SetRGBPattern()` | Sets the RGB values of RGB pattern |
| `GetRGBPattern()` | Gets the current RGB values of the RGB pattern |
| `SetGrayPattern()` | Sets the gray pattern value |
| `GetGrayPattern()` | Gets the current gray pattern value |
| `GetOpenCircuitStatus()` | Gets the current open circuit status of the backlight hardware |
| `EnableLDIMPixelCompensation()` | Enables or disabless the pixel compensation block |
| `EnableLDIM()` | Enables or disables the local dimming module |
| `StartLDIMSequenceTest()` | Starts the local dimming sequence test |
| `SetBacklightTestMode()` | Enables or disables the backlight test mode |
| `EnableWhiteBalance()` | Enables or disables the white balance module |
| `EnableDynamicContrast()` | Enables or disables the dynamic contrast module |
| `EnableLocalContrast()` | Enables or disables the local contrast module |
| `GetLdimZoneShortCircuitStatus()` | Triggers short circuit detection and returns the status |
| `GetNumberOfDimmingZones()` | Retrieves the number of dimming zones supported by the platform |
| `SetCustom2PointWhiteBalance()` | Sets 2Point Custom WhiteBalance for given color,control,picture mode,video source and video format |
| `GetCustom2PointWhiteBalance()` | Gets the Custom2PointWhiteBalance for given color,control, picture mode,video source and video format |
| `GetCustom2PointWhiteBalanceCaps()` | Gets the supported gain and offset ranges, colors, controls, and configuration contexts based on the capabilities |
| `SaveCustom2PointWhiteBalance()` | Saves the Custom2PointWhiteBalance for given color,control, picture mode,video source and video format  |
| `GetPrecisionDetailCaps()` | Gets the supported precision detail range and configuration contexts based on the capabilities |
| `GetPrecisionDetail()` | Gets the precision detail setting for a specified picture mode, video format and video source |
| `SetPrecisionDetail()` | Sets the precision detail setting for a specified picture mode, video format and video source |
| `GetSdrGammaCaps()` | Gets the supported SDR gamma settings and configuration contexts based on the capabilities |
| `GetSdrGamma()` | Gets the current SDR gamma setting for a given picture mode and video source |
| `SetSdrGamma()` | Sets an SDR gamma value for a given picture mode and video source |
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
| `GetDVCalibrationDefault()` | Gets the default Dolby Vision PQ calibration values |
| `GetCMSCaps()` | Gets the supported CMS hue, saturation, and luma ranges, colors, components, and configuration contexts based on the capabilities |
| `GetVideoSourceCaps()` | Gets the supported video sources based on the capabilities |
| `GetVideoFrameRateCaps()` | Gets the supported video frame rates based on the capabilities |
| `GetVideoFormatCaps()` | Gets the supported video formats based on the capabilities |
| `GetVideoResolutionCaps()` | Gets the supported video resolutions based on the capabilities |
| `GetBacklightModeCaps()` | Gets the supported backlight modes and configuration contexts based on the capabilities |
| `SaveBacklightMode()` | Saves the BacklightMode value for a specified picture mode, video format and video source |
| `Set2PointWB()` | Sets 2PointWhiteBalance for the given colorTemperature, color, control, picture mode, video source and video format |
| `Get2PointWB()` | Gets the 2PointWhiteBalance for the given colorTemperature, color, control, picture mode, video source and video format |
| `Get2PointWBCaps()` | Gets the supported gain and offset ranges, color temperatures, colors, controls, and configuration contexts based on the capabilities |
| `Save2PointWB()` | Saves 2PointWB for the given colorTemperature,color, control, picture mode, video source and video format |
| `GetDefault2PointWB()` | Gets the default 2PointWhiteBalance |
| `GetBacklightDimmingLevelCaps()` | Gets the Backlight Dimming Level capabilities and maximum Dimming Level setting value supported by the platform. |
| `SetBacklightDimmingLevel()` | Sets the Dimming Level value for a specified picture mode, video format and video source |
| `GetBacklightDimmingLevel()` | Gets the Dimming Level value for a specified picture mode, video format and video source |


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

    Caller->>HAL:tvInit()
    Note over HAL: Initialize the TV Setting HAL APIs
    HAL->>Driver: Allocates resources
    Driver-->>HAL:return
    HAL->>DPPDB: tvSettings_GetDefaultPQParams() Read default picture profile properites
    DPPDB-->>HAL:return
    HAL->>OPPDB: Copy default picture profile properites
    OPPDB-->>HAL:return
    HAL-->>Caller:return
    Caller->>HAL: SetTVPictureMode()
    Note over HAL: Set the default picture mode entertainment
    HAL->>OPPDB: tvSettings_GetPQParams() Read associated picture properties
    OPPDB-->>HAL:return
    Note over HAL: Reload gamma and white balance if there is a colour temperature value change.
    HAL->>OPPDB: Read associated Gamma and White balance
    OPPDB-->>HAL:return
    Note over HAL: Reload TMAX if there is a LDIM level change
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
    Note over HAL: Reload associated Picture mode and all associated picture properties if there is video format and video source change.
    Note over HAL: Video source change will be notified to caller
    HAL->>OPPDB: Read associated picture mode
    OPPDB-->>HAL:return
    HAL->>OPPDB: Read associated picture properties
    OPPDB-->>HAL:return
    Note over HAL: Reload gamma and white balance if there is a colour temperature value change.
    HAL->>OPPDB: Read associated Gamma and White balance
    OPPDB-->>HAL:return
    Note over HAL: Reload TMAX if there is a LDIM level change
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
SaveSourcePictureMode(), SaveCMS(), SaveCustom2PointWhiteBalance(),Save2PointWB(), etc.
  
<h5>RegisterCallback :</h5>
RegisterVideoFormatChangeCB(), RegisterVideoSourceChangeCB(), RegisterVideoContentChangeCB(), RegisterVideoResolutionChangeCB(), RegisterVideoFrameRateChangeCB(), etc.

<h5>tvSettings_AdvancedSetMethods :</h5>
SetMEMC(), SetAISuperResolution(),SetDigitalNoiseReduction(), SetMPEGNoiseReduction(),SetLocalContrastEnhancement(), SetSdrGamma(), SetPrecisionDetail(), SetDVCalibration(), SetMultiPointWBMatrix(), etc.

<h5>tvSettings_AdvancedGetMethods :</h5>
GetMEMC(), GetAISuperResolution(), GetDigitalNoiseReduction(), GetMPEGNoiseReduction(), GetLocalContrastEnhancement(), GetSdrGamma(), GetPrecisionDetail(), GetDVCalibration(), GetMultiPointWBMatrix(), etc.

##### Set With SaveOnly Flag Sequence

```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    alt is when saveonly flag is 0
    Caller->>HAL: tvSettings_SetMethods
    Note over HAL: APIs to set the values for color temperature
    HAL->>Driver:Sets the values
    Driver-->>HAL:return
    HAL-->>Caller:return
    else is when saveonly flag is 1
    Caller->>HAL: tvSettings_SetMethods
    Note over HAL: APIs to set the values for color temperature
    HAL->>OPPDB: Saves the new values
    OPPDB-->>HAL:return
    HAL-->>Caller:return
    end
```
<h5> LEGEND: </h5>

<h5>tvSettings_SetMethods:</h5>
SetColorTemp_Rgain_onSource(), SetColorTemp_Ggain_onSource(), SetColorTemp_Bgain_onSource(), SetColorTemp_R_post_offset_onSource(), SetColorTemp_G_post_offset_onSource(), SetColorTemp_B_post_offset_onSource()

##### Gamma/TMax sequence(set and save)

```mermaid
sequenceDiagram
participant Caller as Caller
    participant HAL as TV Settings HAL
    participant OPPDB as Override Picture Profile DB
    participant DPPDB as Default Picture Profile DB
    participant Driver as SoC

    Caller->>HAL: tvSettings_SetMethods_GammaTable
    Note over HAL: APIs to set the values for color temperature
    HAL->>Driver:Sets the values
    Driver-->>HAL:return
    HAL-->>Caller:return

    Caller->>HAL: tvSettings_SaveMethods_GammaTable
    Note over HAL: APIs to save the values for color temperature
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

    Caller ->>HAL:tvTerm()
    HAL ->> Driver: Releases all the resources allocated during tvInit()
    Driver-->>HAL:return
    HAL-->>Caller:return
```

#### Functional Diagram

```mermaid
stateDiagram-v2
    [*] --> ClosedState
    ClosedState --> OpenState: tvInit()-Initialize Picture Quality params
    OpenState --> ControlState: Set/Get PQ params
    ControlState --> Validate: Recieve success/failure response from driver
    Validate --> OpenState
    OpenState --> MonitorState: Watch for events
    MonitorState --> NotifyState: Notify events
    NotifyState --> MonitorState
```
