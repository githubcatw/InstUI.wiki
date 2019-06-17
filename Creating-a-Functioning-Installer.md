1. Create an installer using one of the supported installer creators (NSIS/Ghost/InstallShield/Inno Setup).

   **IMPORTANT:**

   - **Ghost: Make sure you provide a default installation type!**

   - **NSIS: Make sure you implement SilentInstall! (P.S. zip2exe does NOT implement that option)**

   - **InstallShield: Use 7.x or newer! .ISS files are not supported!**

   - **Inno:** lol, nothing to do here, most scripts support silent install

2. Clone InstUI or download the [latest release](https://github.com/githubcatw/InstUI/releases/latest) and extract it.

3. Open the `InstUI\Resources` folder and replace:

   - `nslsetup.exe` with your installer

   - `License.txt` with your software's license

4. Open `InstUI.sln` with Visual Studio.

5. Open `Config.cs` and change the values of:

  - `instType` to the installer type

  - `productName` to your product's name

  - `companyName` to your company's name

  - `background` to the background color (HTML hex color codes can be used with `ColorTranslator.FromHtml("your hex code")`)

6. Double-click on Properties in the Solution Explorer.

7. Click `Assembly Information` and edit **Title, Description, Copyright, Company, and Product**

8. Close the Assembly Information window.

9. Click Browse next to the Icon field.

10. Select your icon. **This will be the program's icon. 64x64 works best.**

11. Open `Welcome.cs`.

12. In the Properties, change `Icon` to the same icon as the program. **Do not change anything else!**

13. Repeat steps 11 and 12 for `License.cs`, `Install.cs`, and `Complete.cs`.

14. Click on the `Debug` dropdown in the toolbar and set it to `Release`.

15. Click `Start`.

**Congratulations! You've created an InstUI-based installer!**

_P.S. I tried to make it as user-friendly as possible, but it's still a 15-step process._