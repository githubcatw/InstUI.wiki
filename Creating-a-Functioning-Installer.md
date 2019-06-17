1. Create an installer using one of the supported installer creators (NSIS/Ghost/InstallShield/Inno Setup).

   **IMPORTANT:**

   - **Ghost: Make sure you provide a default installation type!**

   - **NSIS: Make sure you implement SilentInstall! (P.S. zip2exe does NOT implement that option)**

   - **InstallShield: Use 7.x or newer! .ISS files are not supported!**

   - **Inno:** lol, nothing to do here, most scripts support silent install

2. Clone InstUI or download the [latest release](https://github.com/githubcatw/InstUI/releases/latest) and extract it.

3. Open the `InstUI\Resources` folder and edit the following:

   - **nslsetup.exe**: replace with your installer

   - **License.txt**: replace with your software's license