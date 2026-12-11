# Happytime ONVIF Client Library

A lightweight C SDK for adding **ONVIF client** support to NVR, VMS, CMS and embedded devices on Windows.

The library talks directly to ONVIF cameras and NVRs over SOAP/HTTP(S), handling device discovery, authentication, media profiles, PTZ control, imaging, events and more. It ships as a binary SDK with C headers, prebuilt x86/x64 libraries and full example projects.

![Version](https://img.shields.io/badge/version-13.2-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20x86%20%7C%20x64-lightgrey.svg)
![Language](https://img.shields.io/badge/language-C%20%2F%20C%2B%2B-00599C.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**Official product page:** <https://www.happytimesoft.com/products/onvif-client-library/>

---

## Features

- **WS-Discovery** - automatically discover ONVIF devices on the network, with Hello/Bye monitoring and periodic re-probing.
- **Device management** - capabilities, services, device information, network settings, users, scopes, system date/time, reboot, firmware upgrade, backup and restore.
- **Media 1 and Media 2** - profiles, video/audio sources, encoder configurations, RTSP stream URIs, snapshots, OSD and metadata.
- **PTZ** - nodes, configurations, absolute/relative/continuous moves, presets and preset tours.
- **Imaging** - image settings, focus and imaging presets.
- **Events** - push subscriptions with automatic renew and disconnect callbacks, or pull-point subscriptions.
- **Security** - WS-UsernameToken and HTTP Digest authentication, optional HTTPS transport via OpenSSL 3.
- **Extras** - analytics, recording, replay, search, access control, door control, device IO, thermal, credential, access rules, schedule, receiver, provisioning and advanced security services.

## Supported ONVIF services

| ONVIF service | Prefix | Namespace | Version |
| --- | --- | --- | --- |
| Device | `tds` | `http://www.onvif.org/ver10/device/wsdl` | 24.06 |
| Events | `tev` | `http://www.onvif.org/ver10/events/wsdl` | 22.06 |
| Media | `trt` | `http://www.onvif.org/ver10/media/wsdl` | 21.12 |
| Media 2 | `tr2` | `http://www.onvif.org/ver20/media/wsdl` | 23.06 |
| PTZ | `tptz` | `http://www.onvif.org/ver20/ptz/wsdl` | 22.12 |
| Imaging | `timg` | `http://www.onvif.org/ver20/imaging/wsdl` | 22.06 |
| Analytics | `tan` | `http://www.onvif.org/ver20/analytics/wsdl` | 22.06 |
| Recording control | `trc` | `http://www.onvif.org/ver10/recording/wsdl` | 23.06 |
| Search | `tse` | `http://www.onvif.org/ver10/search/wsdl` | 22.06 |
| Replay | `trp` | `http://www.onvif.org/ver10/replay/wsdl` | 21.12 |
| Access control | `tac` | `http://www.onvif.org/ver10/accesscontrol/wsdl` | 21.06 |
| Door control | `tdc` | `http://www.onvif.org/ver10/doorcontrol/wsdl` | 21.06 |
| Device IO | `tmd` | `http://www.onvif.org/ver10/deviceIO/wsdl` | 22.06 |
| Thermal | `tth` | `http://www.onvif.org/ver10/thermal/wsdl` | 22.06 |
| Credential | `tcr` | `http://www.onvif.org/ver10/credential/wsdl` | 21.06 |
| Access rules | `tar` | `http://www.onvif.org/ver10/accessrules/wsdl` | 19.06 |
| Schedule | `tsc` | `http://www.onvif.org/ver10/schedule/wsdl` | 18.12 |
| Receiver | `trv` | `http://www.onvif.org/ver10/receiver/wsdl` | 21.12 |
| Provisioning | `tpv` | `http://www.onvif.org/ver10/provisioning/wsdl` | 18.12 |
| Advanced security | `tas` | `http://www.onvif.org/ver10/advancedsecurity/wsdl` | 25.12 |

## Repository layout

```text
.
├── OnvifClientLibrary/
│   ├── bm/                 # platform, buffer, logging and XML utilities
│   ├── http/               # HTTP client/server and message parsing
│   ├── onvif/              # ONVIF API, request/response types, discovery, events
│   └── openssl/lib/        # OpenSSL import libraries (x86/x64)
├── bin/
│   ├── x86/                # OnvifClientLibrary.dll + OpenSSL runtime DLLs
│   └── x64/
├── lib/
│   ├── x86/                # OnvifClientLibrary.lib
│   └── x64/
├── doc/
│   ├── onvif_client_library_api.pdf
│   └── version.txt
├── OnvifTest/              # Auto-discovery and service test walkthrough
├── OnvifTest2/             # Manual connection, device info and event subscription
├── OnvifTest3/             # Threaded variant of OnvifTest2
└── OnvifTest.sln           # Visual Studio solution
```

## Requirements

- Windows (x86 / x64)
- Visual Studio 2022 (v143 toolset) or a compatible MSVC toolchain
- Windows SDK 10
- OpenSSL 3 runtime DLLs for HTTPS (already included in `bin/`)

## Quick start

### 1. Build the samples

1. Open `OnvifTest.sln` in Visual Studio 2022.
2. Select the `x86` or `x64` platform.
3. Build the solution. The executables are written to the project output folders and use the DLLs from `bin/<arch>`.

### 2. Link the SDK in your own project

Add the include directories:

```text
OnvifClientLibrary/bm
OnvifClientLibrary/http
OnvifClientLibrary/onvif
```

Add the library directory and dependency (`x64` shown):

```text
lib/x64
OnvifClientLibrary.lib
ws2_32.lib
```

Copy `bin/x64/OnvifClientLibrary.dll`, `libcrypto-3-x64.dll` and `libssl-3-x64.dll` next to your executable. For static linking, define `HT_STATIC` and link the static libraries instead.

Also define the same feature macros used by the prebuilt SDK, otherwise the public structures will not match the library ABI. See `OnvifTest/OnvifTest.vcxproj`:

```text
PROFILE_C_SUPPORT;PROFILE_G_SUPPORT;THERMAL_SUPPORT;CREDENTIAL_SUPPORT;
ACCESS_RULES;SCHEDULE_SUPPORT;RECEIVER_SUPPORT;IPFILTER_SUPPORT;
DEVICEIO_SUPPORT;PROVISIONING_SUPPORT;SECURITY_SUPPORT
```

### 3. Connect to a device

```c
#include "sys_inc.h"
#include "http.h"
#include "http_parse.h"
#include "onvif.h"
#include "onvif_api.h"

int main(void)
{
    network_init();
    sys_buf_init(64);
    http_msg_buf_init(64);

    ONVIF_DEVICE dev;
    memset(&dev, 0, sizeof(dev));

    onvif_initDevice(&dev, "192.168.1.64", 80, 0);      /* host, port, https */
    onvif_SetAuthInfo(&dev, "admin", "admin");
    onvif_SetAuthMethod(&dev, AuthMethod_UsernameToken);
    onvif_SetReqTimeout(&dev, 5000);                    /* milliseconds */

    /* Synchronize the clock first: UsernameToken authentication depends on it. */
    if (!GetSystemDateAndTime(&dev) || !GetCapabilities(&dev))
    {
        printf("error: %s\n", onvif_GetErrString(&dev));
        onvif_free_device(&dev);
        return -1;
    }

    if (GetDeviceInformation(&dev))
    {
        printf("Manufacturer : %s\n", dev.DeviceInformation.Manufacturer);
        printf("Model        : %s\n", dev.DeviceInformation.Model);
        printf("Firmware     : %s\n", dev.DeviceInformation.FirmwareVersion);
    }

    /* Media 1: profiles and RTSP stream URIs. */
    if (GetProfiles(&dev))
    {
        GetStreamUris(&dev, TransportProtocol_RTSP);

        for (ONVIF_PROFILE * p = dev.profiles; p; p = p->next)
        {
            printf("Profile %s : %s\n", p->name, p->stream_uri);
        }
    }

    /* Grab a JPEG snapshot from the current profile. */
    unsigned char * jpeg = NULL;
    int jpeg_len = 0;

    if (dev.curProfile && GetSnapshot(&dev, dev.curProfile->token, &jpeg, &jpeg_len))
    {
        printf("snapshot: %d bytes\n", jpeg_len);
        FreeBuff(jpeg);
    }

    onvif_free_device(&dev);
    http_msg_buf_deinit();
    sys_buf_deinit();
    return 0;
}
```

Always call `GetSystemDateAndTime` before authenticated requests. ONVIF devices reject UsernameToken requests whose timestamp is too far from the device clock.

## Device discovery

```c
#include "onvif_probe.h"

void onProbe(DEVICE_BINFO * info, int msgtype, void * user)
{
    if (msgtype != PROBE_MSGTYPE_MATCH)
    {
        return;
    }

    printf("found %s (%s:%d)\n",
           info->EndpointReference,
           info->XAddr.host,
           info->XAddr.port);

    ONVIF_DEVICE dev;
    memset(&dev, 0, sizeof(dev));

    onvif_initDevice(&dev, info->XAddr.host, info->XAddr.port, info->XAddr.https);
    onvif_SetAuthInfo(&dev, "admin", "admin");
    onvif_SetAuthMethod(&dev, AuthMethod_UsernameToken);

    /* Use dev here, then call onvif_free_device(&dev) when done. */
}

/* ... */
set_probe_cb(onProbe, NULL);
set_probe_interval(30);          /* seconds */
start_probe(NULL, 30);           /* NULL = all interfaces */

/* ... call stop_probe() when shutting down */
```

The callback also reports `PROBE_MSGTYPE_HELLO` and `PROBE_MSGTYPE_BYE`. Use `set_monitor_cb` to watch a single device.

## Event subscription

```c
#include "onvif_event.h"

void onEvent(Notify_REQ * req, void * user)
{
    for (NotificationMessageList * m = req->notify; m; m = m->next)
    {
        printf("event: %s\n", m->NotificationMessage.Topic);
    }
}

/* ... */
onvif_event_init(1, NULL, 30100, 0, NULL, 0, NULL, NULL, 1, 10);
onvif_set_event_notify_cb(onEvent, NULL);

if (dev.Capabilities.events.support)
{
    Subscribe(&dev, 0);          /* index is returned in the notify callback */
}

/* ... */
Unsubscribe(&dev);
onvif_event_deinit();
```

For pull-point events, use `CreatePullPointSubscription` followed by `PullMessages`.

## API overview

| Header | Contents |
| --- | --- |
| `onvif_cln.h` | Full ONVIF client API, one function per ONVIF operation (`onvif_tds_*`, `onvif_trt_*`, `onvif_ptz_*`, `onvif_tev_*`, ...). |
| `onvif_api.h` | Simplified helpers for common tasks: capabilities, profiles, stream URIs, snapshots, subscribe/pull, firmware upgrade, backup/restore. |
| `onvif_probe.h` | WS-Discovery probe and device monitor callbacks. |
| `onvif_event.h` | Event server, push subscriptions and notification callbacks. |
| `onvif_req.h` / `onvif_res.h` | Request and response structures for every ONVIF operation. |
| `onvif_cm.h` | Common types, enums, error codes and limits. |

All public APIs comply with the ONVIF specifications. For interface details, refer to the
[ONVIF specifications](https://www.onvif.org/profiles/specifications/) and the
[ONVIF Application Programmer's Guide](https://www.onvif.org/wp-content/uploads/2016/12/ONVIF_WG-APG-Application_Programmers_Guide-1.pdf).

## Examples

| Project | Description |
| --- | --- |
| `OnvifTest.cpp` | Discovers ONVIF devices automatically, then exercises device, media, PTZ, imaging, event, recording, search, security and other services. |
| `OnvifTest2.cpp` | Connects to a device manually (`ip port https user pass`), reads device information and subscribes to events. |
| `OnvifTest3.cpp` | Threaded version of `OnvifTest2.cpp`, suitable as a starting point for a multi-device client. |

## Error handling

Every ONVIF call returns `BOOL`. When a call fails, inspect the device state:

```c
if (!GetDeviceInformation(&dev))
{
    if (dev.authFailed)
    {
        printf("authentication failed\n");
    }

    switch (dev.errCode)
    {
    case ONVIF_ERR_ConnFailure:      printf("connect failure\n");        break;
    case ONVIF_ERR_RecvTimeout:      printf("receive timeout\n");        break;
    case ONVIF_ERR_HttpResponseError:
        printf("fault: %s / %s / %s\n", dev.fault.Code, dev.fault.Subcode, dev.fault.Reason);
        break;
    default:
        printf("error: %s\n", onvif_GetErrString(&dev));
        break;
    }
}
```

## Documentation

- API reference (PDF): [`doc/onvif_client_library_api.pdf`](doc/onvif_client_library_api.pdf)
- Product page: <https://www.happytimesoft.com/products/onvif-client-library/>
- Version history: <https://www.happytimesoft.com/products/onvif-client/version-history.html>
- How-to guides: <https://www.happytimesoft.com/howto/howto.html>
- Downloads: <https://www.happytimesoft.com/download.html>

## License

The SDK is distributed under the MIT License. See [`LICENSE`](LICENSE). Redistribution in binary form, with or without modification, is permitted.

## Support

For questions, bug reports or commercial support, please contact Happytimesoft through the
[product page](https://www.happytimesoft.com/products/onvif-client-library/).
