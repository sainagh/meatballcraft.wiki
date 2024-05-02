# Method 1: JVM Arguments [EASY]

JVM (Java Virtual Machine) arguments are 'Java settings' that can be added to make Meatballcraft run smoother!

## For CurseForge
NOTE: Curseforge applies JVM arguments to all modpacks, in some cases it can make other packs run worse, or not run at all.
1. Go to Settings (bottom left of CurseForge menu)
2. Game Specific > Minecraft
3. Scroll all the way to the bottom
4. Set 'allocated memory' between 8 GB and 10 GB
5. Copy and paste the arguments from this page (Option 1 or Option 2) to the 'additional arguments' field

## JVM Arguments
### Option 1
-Xss4M -Dfile.encoding=GBK -XX:+AggressiveOpts -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:+CMSConcurrentMTEnabled -XX:ParallelGCThreads=8 -Dsun.rmi.dgc.server.gcInterval=1800000 -XX:+UnlockExperimentalVMOptions -XX:+ExplicitGCInvokesConcurrent -XX:MaxGCPauseMillis=50 -XX:+AlwaysPreTouch -XX:+UseStringDeduplication -Dfml.ignorePatchDiscrepancies=true -Dfml.ignoreInvalidMinecraftCertificates=true -XX:-OmitStackTraceInFastThrow -XX:+OptimizeStringConcat -XX:+UseAdaptiveGCBoundary -XX:NewRatio=3 -Dfml.readTimeout=90 -XX:+UseFastAccessorMethods -XX:CMSInitiatingOccupancyFraction=75 -XX:+CMSScavengeBeforeRemark -XX:+UseCMSInitiatingOccupancyOnly
### Option 2 (better on some computers)
-XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+AggressiveOpts -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=300M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -XX:+UseStringDeduplication -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=32M -XX:G1NewSizePercent=23 -XX:G1MaxNewSizePercent=40 -XX:G1ReservePercent=20 -XX:SurvivorRatio=16 -XX:G1MixedGCCountTarget=3 -XX:G1MixedGCLiveThresholdPercent=90 -XX:InitiatingHeapOccupancyPercent=10 -XX:MaxTenuringThreshold=2 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99 -XX:+ExplicitGCInvokesConcurrent

# Method 2: External Performance Mods [Medium]


# Method 3: Using Java 22 [Medium]






Install [Prism Launcher](https://prismlauncher.org/).
Download and install MBC modpack via Prism.
Run the MBC instance once.
Install [Java 21](https://www.azul.com/downloads/?package=jdk#zulu).
Get [latest [Stable] MMC instance](https://github.com/CleanroomMC/CleanroomMMC/actions/runs/8371232148) (Artifacts ➜ Cleanroom_MMC).
In Prism, Add Instance ➜ Import ➜ Cleanroom_MMC.zip.
Edit the instance ➜ Settings ➜ Java Installation ➜ set to your Java 21 path (/bin/javaw.exe).
Allocate at least 5000MB for both memory settings (experiment with less, i haven't gotten to improve it yet).
Set Java Arguments to one of the args listed below.
Launch CleanroomMMC instance once.
Transfer the minecraft/ folder from MBC to .minecraft/ in CleanroomMMC. Consider maybe using [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html) for a "Junction".
12.config/forge_early.cfg ➜ set INPUT_SCROLL_SPEED to 120 .
Disable !mixinbooter, RenderLib, EntityCulling, nothirium,Sledgehammer and configanytime mods if present.
update  Railcraft to latest.
update [vintagefix](https://github.com/embeddedt/VintageFix/actions/runs/8500215159).
config/immersiveengineering.cfg ➜ B:railcraft=false (under compat)
config/loliasm.cfg ➜ B:filePermissionsCacheCanonicalization=false
Add [Fugue 0.5.4](https://github.com/CleanroomMC/Fugue/releases/tag/0.5.4)
Add [Vintagium](https://github.com/Asek3/sodium-1.12/actions) if you don't want to use Optifine.