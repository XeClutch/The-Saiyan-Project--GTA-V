> [!NOTE]
> **Historical Project | Early Independent Development**
>
> The Saiyan Project was developed during my teenage years as an independent exploration of reverse engineering, runtime instrumentation, and the scripting architecture of Grand Theft Auto V on Xbox 360.
>
> The project originated within the Xbox 360 modding community and includes functionality developed for modifying proprietary game behavior. It is preserved as a historical account of that work, not as an example of authorized security research.
>
> The source code reflects my technical knowledge and development practices at the time, prior to gaining professional software engineering experience. Its architecture, organization, and implementation should not be considered representative of my current engineering standards.
>
> Originally authored around the year 2014. Open sourced and uploaded to GitHub around 2015.

# The Saiyan Project: GTA V
The Saiyan Project is a sysdll written for the Xbox 360. This sysdll will exploit GTA V's script VM when the game is launched. Several hooks are installed in the games memory for several different purposes. Read the source if you're interested.

# Credz
[XeClutch](http://www.github.com/xeclutch/) - Hook to script VM, developer mode patch, ban bypass, and most other scripts/patches/hooks.

[proditaki](http://www.github.com/proditaki/) - Bypass for script.rpf checks, help with bypass for update.rpf checks bypass for vehicle creation, and the method used to spawn vehicles.
