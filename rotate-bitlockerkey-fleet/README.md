# Rotate Windows BitLocker recovery keys and escrow them to Fleet

Fleet can't rotate Windows BitLocker recovery keys on demand yet. If you rotate a key with `manage-bde` or `Add-BitLockerKeyProtector`, the drive gets a new key, but Fleet keeps showing the old one, which no longer unlocks the disk. `Rotate-BitLockerKey-Fleet.ps1` rotates the recovery password on a host's OS volume and escrows the new key to Fleet in one run, so the key shown in Fleet stays correct.

The script only rotates the OS volume. It doesn't support hosts that use Fleet host identity certificates.

> **Warning:** Fleet doesn't support this script. It calls the same internal endpoint that fleetd uses to escrow keys, and internal endpoints can change between Fleet releases without notice. Test it again after every Fleet upgrade, and switch to Fleet's built-in rotation once [Windows support ships](https://github.com/fleetdm/fleet/issues/59145).


## Prerequisites

On the host:

- Windows with the OS volume fully encrypted by BitLocker
- Enrolled in Fleet, with fleetd installed
- Windows PowerShell 5.1 or later
- SYSTEM or administrator rights (Fleet runs scripts as SYSTEM)
- HTTPS access to the Fleet server, with TLS 1.2 or later (the script refuses `http://` URLs)

In Fleet:

- Fleet 4.95.0 or later, with `server.private_key` configured
- The host enrolled in Fleet's Windows MDM
- Disk encryption turned on for the host's fleet
- Script execution turned on for fleetd, if you run the script through Fleet

> **Note:** If disk encryption is off for the host's fleet, Fleet accepts the key but doesn't store it. The script still reports success, so check the host's activity feed to confirm the escrow.


## How the script works

1. Checks the host before changing anything. It detects the Fleet URL and fleetd folder, confirms the OS volume is fully encrypted, and confirms fleetd's node key exists.
2. Adds a new recovery password protector to the OS volume. The existing protectors stay in place.
3. Sends the new key to Fleet with `POST /api/fleet/orbit/disk_encryption_key`, authenticated with the host's fleetd node key.
4. Finishes based on Fleet's response, so the drive always has a recovery key that Fleet can show.

| Fleet's response | What the script does | Result |
|:---|:---|:---|
| HTTP 204 | Removes the old recovery password protectors | Rotation complete, and Fleet shows the new key |
| HTTP 4xx | Removes the new protector | Nothing changes, and Fleet's existing key still works |
| No response, a redirect, or HTTP 5xx | Keeps the old and new protectors | Whichever key Fleet holds still unlocks the drive |

The script treats HTTP 5xx as an unknown outcome, not a rejection. A proxy or load balancer can return a 5xx after Fleet has already stored the key.

The script never removes TPM protectors or any other protector type.


## Configure the script

The script detects its settings from the fleetd service, so most hosts need no changes. To override detection, set these variables at the top of the script:

| Variable | Default | Description |
|:---|:---|:---|
| `$FleetUrl` | Detected | Fleet server URL. |
| `$OrbitRoot` | Detected, or `C:\Program Files\Orbit` | Install folder for fleetd. |
| `$MountPoint` | `$env:SystemDrive` | Volume to rotate, usually `C:`. |

The script reads `HKLM\SYSTEM\CurrentControlSet\Services\Fleet osquery`. Current fleetd installers store settings in the `Environment` value (`ORBIT_FLEET_URL` and `ORBIT_ROOT_DIR`). Older installers pass them as `--fleet-url` and `--root-dir` flags in `ImagePath`. The script checks both and logs which values it used.


## Run the script

To run the script through Fleet:

1. Upload `Rotate-BitLockerKey-Fleet.ps1` to Fleet as a script.
2. Run it on one test host.
3. Verify the run.
4. Run it on more hosts.

To run the script locally, open PowerShell as an administrator and run:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Rotate-BitLockerKey-Fleet.ps1
```

The script logs every step to standard output, with a timestamp and a level (`INFO`, `WARN`, or `ERROR`). Fleet saves this output with the script run. The log lists the volume's key protectors before the change and after it, so you can always see the host's final state.

The script exits with code `0` when it rotates and escrows the key. It exits with code `1` for any failure.

Here's an example log from a successful run, shortened:

```text
2026-11-27 10:15:02 [INFO] BitLocker recovery key rotation starting on LAPTOP-042
2026-11-27 10:15:02 [INFO] Fleet URL: https://fleet.example.com (detected from service Environment (ORBIT_FLEET_URL))
2026-11-27 10:15:02 [INFO] fleetd root: C:\Program Files\Orbit (detected from service Environment (ORBIT_ROOT_DIR))
2026-11-27 10:15:02 [INFO] Step 0: preflight checks
2026-11-27 10:15:02 [INFO] Volume status: FullyEncrypted | Protection: On | Method: XtsAes256
2026-11-27 10:15:03 [INFO] Step 1: adding new recovery password protector
2026-11-27 10:15:03 [INFO] New recovery password (masked): 123456-******-******-******-******-******-******-654321
2026-11-27 10:15:03 [INFO] Step 2: escrowing new key to Fleet (https://fleet.example.com/api/fleet/orbit/disk_encryption_key)
2026-11-27 10:15:04 [INFO] Fleet responded HTTP 204
2026-11-27 10:15:04 [INFO] Step 3: finishing based on escrow outcome
2026-11-27 10:15:04 [INFO] SUCCESS: recovery key rotated and escrowed. New protector ID: {A1B2...}
2026-11-27 10:15:04 [INFO] Finished with exit code 0
```


## Verify the rotation

1. Confirm the script output ends with `SUCCESS` and exit code `0`.
2. In Fleet, open the host and check its activity feed for an escrowed disk encryption key activity at the time of the run.
3. Open the host's disk encryption key in Fleet. Compare its first and last 6-digit groups with the masked key in the log. They should match.


## Troubleshooting

**Could not detect the Fleet URL**

The script can't find fleetd's settings in the registry. Confirm the `Fleet osquery` service exists, or set `$FleetUrl` in the script.

**Volume isn't fully encrypted**

BitLocker is still encrypting or decrypting the volume. Wait until it's fully encrypted, then run the script again.

**Node key not found**

The host isn't enrolled, or fleetd is installed in a custom folder. Confirm the host is enrolled in Fleet, or set `$OrbitRoot` in the script.

**Host uses a Fleet host identity certificate**

This host signs its requests to Fleet, and the script can't. The script doesn't support these hosts.

**Fleet responded HTTP 401**

Fleet rejected the host's node key. Check the host's status in Fleet. It may need to enroll again.

**Fleet responded HTTP 400**

The host may not be enrolled in Fleet's Windows MDM. Enroll the host, then run the script again.

**Fleet responded HTTP 5xx**

Fleet or a proxy in front of it hit an error, for example a missing `server.private_key` or a gateway timeout. The script kept both protectors, because Fleet may have stored the key. Check the Fleet server logs and configuration, then run the script again.

**Fleet URL isn't an https:// URL**

The script only sends keys over HTTPS. Set `$FleetUrl` to the HTTPS address of the Fleet server.

**Fleet responded HTTP 301, 302, 307, or 308**

The script never follows redirects, so it doesn't send the key to another address. Set `$FleetUrl` to the final Fleet server URL, then run the script again. The script kept both protectors.

**No response from Fleet**

A network, DNS, proxy, or TLS problem blocked the request. The script kept both protectors, so the host is safe. If the log also warns about a custom Fleet server certificate, make sure Windows trusts that certificate authority. Fix the connection, then run the script again.

**Success, but Fleet still shows the old key**

Disk encryption is probably off for the host's fleet, so Fleet didn't store the key. Turn on disk encryption for the fleet, then run the script again.

**Could not remove old protector**

Fleet has the new key, but the old key still unlocks the drive. Remove the old protector manually with the ID from the log:

```powershell
manage-bde -protectors -delete C: -id {ID}
```

To list a host's protectors at any time, run `manage-bde -protectors -get C:`.


## Security

The script never logs the full recovery password. The log shows only the first and last 6-digit groups, which is enough to match the key in Fleet but not to unlock the drive.

The script never logs fleetd's node key. It reads the key from `secret-orbit-node-key.txt`, which only SYSTEM and administrators can read.

The script sends the recovery password only to the Fleet URL that fleetd uses on that host. It requires HTTPS and never follows redirects, so the key can't be sent to another address. Fleet encrypts the key with `server.private_key` before storing it.


## Maintain the script

This script depends on fleetd internals and was tested with Fleet 4.95.x (source as of November 27, 2026). After every Fleet or fleetd upgrade, run it on one test host. If something breaks, check these files in the [Fleet repository](https://github.com/fleetdm/fleet):

| What to check | File |
|:---|:---|
| Escrow request | `client/orbit_client.go`, `server/fleet/api_orbit.go` |
| Server-side handling | `server/service/orbit.go` |
| Installer registry settings | `orbit/pkg/packaging/windows_templates.go` |
| Paths and file names for fleetd | `orbit/pkg/update/options_windows_amd64.go`, `orbit/pkg/constant/constant.go` |
