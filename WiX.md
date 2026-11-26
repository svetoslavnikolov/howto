# Create an MSI installer with WiX (CMake + CPack)

The WiX Toolset builds `.msi` installers. CPack, which comes with CMake, generates the WiX files
from your `install()` rules. Windows Installer then does everything that
[1_install.cmd](./1_install.cmd.md) and [2_uninstall.cmd](./2_uninstall.cmd.md) do, with no scripts:

| Script | WiX replacement |
|---|---|
| `AddToMenu` / `RemoveFromMenu` | Start menu shortcuts (two CPack settings) |
| `RegisterFileType` / `UnregisterFileType` | `<ProgId>` + `<Extension>` |
| `RegisterTemplate` / `UnregisterTemplate` | `<RegistryValue>` for the `ShellNew` key |
| Icons (`Tool1.ico`, ...) | Installed as ordinary files and used by the file types |

Uninstalling (also with `winget uninstall`) removes all shortcuts and registry entries automatically.

## Install WiX

* CMake 3.30 or newer: WiX v4+
  ```
  dotnet tool install --global wix
  ```
* Older CMake: WiX v3
  ```
  winget install -e --id WiXToolset.WiXToolset
  ```

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.30)
project(MyTools VERSION 1.0.0 LANGUAGES CXX)

add_executable(Tool1 src/tool1.cpp)
add_executable(Tool2 src/tool2.cpp)
add_executable(Tool3 src/tool3.cpp)

# Files in the installer
install(TARGETS Tool1 Tool2 Tool3 RUNTIME DESTINATION bin)
install(FILES icons/Tool1.ico icons/Tool2.ico icons/Tool3.ico DESTINATION bin)
install(FILES templates/Empty.tmdb DESTINATION templates)

# MSVC runtime DLLs
include(InstallRequiredSystemLibraries)

# --- Packaging ---
set(CPACK_GENERATOR "WIX")
set(CPACK_PACKAGE_NAME "MyTools")
set(CPACK_PACKAGE_VENDOR "Your Name")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_INSTALL_DIRECTORY "MyTools")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_SOURCE_DIR}/LICENSE.txt")

# Generate ONCE with [guid]::NewGuid() and never change it.
# Windows (and winget upgrade) use it to recognize upgrades.
set(CPACK_WIX_UPGRADE_GUID "PUT-A-FIXED-GUID-HERE")
set(CPACK_WIX_VERSION 4)          # remove when using WiX v3

# Start menu shortcuts (replaces AddToMenu)
# pairs of: exe name without .exe ; shortcut text
set(CPACK_PACKAGE_EXECUTABLES "Tool1;Tool1;Tool2;Tool2;Tool3;Tool3")
set(CPACK_WIX_PROGRAM_MENU_FOLDER "My Tools")

# File types and template (replaces RegisterFileType / RegisterTemplate)
set(CPACK_WIX_PATCH_FILE "${CMAKE_SOURCE_DIR}/packaging/wix_patch.xml")

include(CPack)
```

## packaging/wix_patch.xml

```xml
<CPackWiXPatch>

  <!-- RegisterFileType .pmdb Tool1 -->
  <CPackWiXFragment Id="CM_CP_bin.Tool1.exe">
    <ProgId Id="Tool1.Document" Description="Tool1 Database"
            Icon="CM_FP_bin.Tool1.ico" IconIndex="0" Advertise="no">
      <Extension Id="pmdb">
        <Verb Id="open" TargetFile="CM_FP_bin.Tool1.exe" Argument="&quot;%1&quot;" />
      </Extension>
    </ProgId>
  </CPackWiXFragment>

  <!-- RegisterFileType .tmdb Tool2 -->
  <CPackWiXFragment Id="CM_CP_bin.Tool2.exe">
    <ProgId Id="Tool2.Document" Description="Tool2 Database"
            Icon="CM_FP_bin.Tool2.ico" IconIndex="0" Advertise="no">
      <Extension Id="tmdb">
        <Verb Id="open" TargetFile="CM_FP_bin.Tool2.exe" Argument="&quot;%1&quot;" />
      </Extension>
    </ProgId>
  </CPackWiXFragment>

  <!-- RegisterFileType .smlist Tool3 -->
  <CPackWiXFragment Id="CM_CP_bin.Tool3.exe">
    <ProgId Id="Tool3.Document" Description="Tool3 Database"
            Icon="CM_FP_bin.Tool3.ico" IconIndex="0" Advertise="no">
      <Extension Id="smlist">
        <Verb Id="open" TargetFile="CM_FP_bin.Tool3.exe" Argument="&quot;%1&quot;" />
      </Extension>
    </ProgId>
  </CPackWiXFragment>

  <!-- RegisterTemplate Empty.tmdb .tmdb  (Explorer: New -> Tool2 Database) -->
  <CPackWiXFragment Id="CM_CP_templates.Empty.tmdb">
    <RegistryValue Root="HKCR" Key=".tmdb\ShellNew" Name="FileName"
                   Type="string" Value="[#CM_FP_templates.Empty.tmdb]" />
  </CPackWiXFragment>

</CPackWiXPatch>
```

### IDs

CPack names each installed file `CM_FP_<path>` and the component that holds it `CM_CP_<path>`,
with `/` replaced by `.`. Example: `bin/Tool1.exe` -> `CM_FP_bin.Tool1.exe`.
`[#fileId]` expands to the file's full installed path.

If an ID is not found, run `cpack` once and look up the exact names in
`build/_CPack_Packages/win64/WIX/files.wxs`.

## Build the MSI

```
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
cd build
cpack -C Release
```

Result: `MyTools-1.0.0-win64.msi`

## Test silent install / uninstall (as winget does)

```
msiexec /i MyTools-1.0.0-win64.msi /qn
msiexec /x MyTools-1.0.0-win64.msi /qn
```

## Notes

* The scripts register per user (`HKCU`). The MSI installs per machine by default
  (`HKLM`/`HKCR`, shared Start menu), so all users get the shortcuts and file types.
* Increase `project(... VERSION ...)` for every release. Otherwise upgrades may not work.
* Running the `.cmd`/`.ps1` scripts as MSI custom actions is possible but not recommended:
  they depend on the PowerShell execution policy, are not rolled back if the install fails,
  and can leave entries behind if the uninstall script fails.
* To publish with winget: upload the `.msi` to a GitHub release and run
  `wingetcreate new <url-to-msi>`.
