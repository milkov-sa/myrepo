# myrepo
Мой репозиторий
```json
    "client-classes": [
      {
        "name": "WDS-UEFI-64",
        "test": "(pkt4.giaddr == 10.10.11.1 or pkt4.giaddr == 10.10.11.9) and substring(option[60].hex,0,20) == 'PXEClient:Arch:00007'",
        "next-server": "10.10.11.9",
        "boot-file-name": "boot\\x64\\wdsmgfw.efi",
        "option-data": [
          {
            "code": 66,
            "data": "10.10.11.9",
            "name": "tftp-server-name"
          },
          {
            "code": 67,
            "data": "boot\\x64\\wdsmgfw.efi",
            "name": "boot-file-name"
          }
        ]
      },
      {
        "name": "WDS-Legacy",
        "test": "(pkt4.giaddr == 10.10.11.1 or pkt4.giaddr == 10.10.11.9) and substring(option[60].hex,0,20) == 'PXEClient:Arch:00000'",
        "next-server": "10.10.11.9",
        "boot-file-name": "boot\\x64\\wdsnbp.com",
        "option-data": [
          {
            "code": 66,
            "data": "10.10.11.9",
            "name": "tftp-server-name"
          },
          {
            "code": 67,
            "data": "boot\\x64\\wdsnbp.com",
            "name": "boot-file-name"
          }
        ]
      },
      {
        "boot-file-name": "",
        "name": "UEFI-64",
        "next-server": "0.0.0.0",
        "option-data": [
          {
            "always-send": false,
            "code": 67,
            "csv-format": true,
            "data": "altlinux_gpp/ipxe.efi",
            "name": "boot-file-name",
            "never-send": false,
            "space": "dhcp4"
          },
          {
            "always-send": false,
            "code": 17,
            "csv-format": true,
            "data": "/altlinux_gpp",
            "name": "root-path",
            "never-send": false,
            "space": "dhcp4"
          }
        ],
        "option-def": [ ],
        "server-hostname": "",
        "test": "not (pkt4.giaddr == 10.10.11.1 or pkt4.giaddr == 10.10.11.9) and substring(option[60].hex,0,20) == 'PXEClient:Arch:00007'"
      },
      {
        "boot-file-name": "",
        "name": "Legacy",
        "next-server": "0.0.0.0",
        "option-data": [
          {
            "always-send": false,
            "code": 67,
            "csv-format": true,
            "data": "altlinux_gpp/undionly.kpxe",
            "name": "boot-file-name",
            "never-send": false,
            "space": "dhcp4"
          },
          {
            "always-send": false,
            "code": 17,
            "csv-format": true,
            "data": "/altlinux_gpp",
            "name": "root-path",
            "never-send": false,
            "space": "dhcp4"
          }
        ],
        "option-def": [ ],
        "server-hostname": "",
        "test": "not (pkt4.giaddr == 10.10.11.1 or pkt4.giaddr == 10.10.11.9) and substring(option[60].hex,0,20) == 'PXEClient:Arch:00000'"
      }
    ],
```
