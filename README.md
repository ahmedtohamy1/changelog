------
2 January 2027  
Moved To Linux 6.18 (618-r1 To r12)

**Device:**  
Switched To 6.18 Kernel  
Fixed Dolby Having No Effect (now switched on with the command of our own DSP)  
Fixed No Sound On Phones With FourSemi Speakers (also fixes the laggy volume keys and the freezes there)  
Fixed Silent USB-C Headphones  
Tuned The Power HAL For schedutil In Place Of WALT  
Use A PELT Half-Life Of 16 ms (the cpu reacts faster to load)  
Stop Reading Swap Ahead (not needed with zram)

**Kernel - Common:**  
Moved From 6.12 To Linux 6.18  
Upstreamed To Latest Google Patches 6.18-LTS 6.18.70  
Built With Clang 24.0.1 (r639965)  
Updated Inbuilt KernelSU Next To 3.5.0 (update the app to 3.5.0 too)  
Updated BORE Scheduler To 7.0.6  
Added CASS Scheduler (Sultan)  
Switched From WALT To schedutil With Sultan's Tuning  
Backported Newer Scheduler Fixes From Mainline  
Updated SSG I/O Scheduler (still the default)  
Faster Binder With Own Memory Caches And Less Waiting On Locks  
Fixed A Use After Free In binderfs  
Fixed A Deadlock In ADIOS I/O Scheduler  
Use fq_codel For Network Queues  
Use LSE Atomics Everywhere (Sultan)  
Dropped Old 6.12 Patches That 6.18 Doesn't Need  
Misc. Fixes

**Kernel - Platform (soc-repo):**  
Ported All Platform Drivers To Linux 6.18  
Added cliffs Support To The 6.18 Drivers (clocks, llcc, remoteproc)  
Fixed Slow Storage On 6.18 (UFS requests complete in the interrupt)  
Fixed Memory Unmapping In The IOMMU Driver  
Fixed Memory Bandwidth Scaling Not Starting  
Added Support For Analog USB-C Headphone Adapters  
Removed smart_batt And smart_fv From The Battery Driver  
Misc. Fixes

**Kernel - Modules (vendor drivers):**  
Ported All Drivers To Linux 6.18  
Fixed The Recovery Of Stuck Camera Requests  
Fixed A Use After Free In Mobile Data  
Fixed Missed Replies In The Wi-Fi Driver  
Fixed Audio Releasing The Wrong Buffer  
Added Missing Size Checks In qseecom And tz_log  
Misc. Fixes

**Kernel - Device Trees:**  
Ported cliffs And peridot Device Trees To Linux 6.18  
Added The Cell Sizes 6.18 Needs (Fixed The Reboot At Boot)  
Gave The USB Controller Three Interrupters (Fixed USB-C Headphones)  
Linked The Type-C Port To The Audio Switch

**Rom:**  
Latest Synkaeon android 17 QPR2 sources  
Added HyperOS Rings Charging Animation  
Matched The ColorOS Style To ColorOS 17  
Fixed Folders Jumping To The Top While Opening  
Fixed The Weights Of One UI Sans

31 December 2026  
First Release On Linux 6.12 (r1 To r29, marks weeks of continous work)

**Device:**  
Switched To 6.12 Kernel  
Updated Blobs To HyperOS 4 (OS4.0.1.0.XNPEUXM)  
Updated miuicamera to 6.7 latest from HyperOS 4 (OS4.0.1.0.XNPEUXM)  
Updated Adreno Driver To 0800.77 (native gpu drivers supported by the new kernel and hals not like those weird modules)  
Updated Display Libraries From OnePlus 15 (sm8850)  
Updated Audio HAL And Dolby From SM8850 HyperOS 4 (OS4.0.1.0.XNPEUXM)  
Updated Video Codecs From SM8850  
Updated Bluetooth HAL From SM8850  
Updated Mobile Data Daemons, cnss-daemon And shsusrd From SM8850  
Updated FastRPC User Space From SM8850  
Updated Secure Element From SM8850  
Updated 75 More System Libraries And Services From SM8850  
Replaced Xiaomi's Display Stack  
Built The Display Stack From Source And Moved To SM8850 Display HAL  
Compose The Screen With Vulkan  
Rounded Corners Are Drawn By The Display chip Hardware (proper sm8850 hal feature, reduced panel layouts from 6 to 4)  
Let Apps Tell The CPU When A Frame Is Late (ADPF Hint Sessions)  
Enable enchanced HDR (proper sm8850 hal feature)  
Use The Color Modes Of The Panel declared by the new kernel and the new hal  
Moved To SM8850 Audio HAL With Dolby 3.14 (proper hw dolby implementation now dolby proccess on its chip not cpu)  
Hand The Call State To The Audio HAL  
Reworked The Light Sensor To Measure How Much The Screen Leaks (proper fix for auto brightness)  
Replaced mi_thermald With Our Own rust engine (Agmad peridot-thermald)  
Moved To Qualcomm Thermal HAL  
Added Agmad Peridot App (Thermal Profiles, Game Mode, Sound, HBM)  
Added High Touch Polling Rate Service (native 480hz)  
Added Dolby And MIUI Camera 6.7 From HyperOS 4  
Fixed Mobile Data With The SM8850 Daemons  
Fixed The Owner Of The Charger Files At Boot  
Use LZ4 For zram  
Added SELinux Rules For The SM8850 HALs  
Removed mi_thermald, citsensorservice And irsc_util  
Misc. Fixes

**Kernel - Common:**  
Moved From 6.1 To Linux 6.12  
Upstreamed To Latest Google Patches 6.12-LTS 6.12.123  
Built With Clang 24.0.1 (r639965)  
Inbuilt KernelSU Next 3.4.2  
Added BORE 7.0.4 Scheduler  
Added SSG I/O Scheduler From Samsung And Made It Default  
Added ADIOS 3.3.0 I/O Scheduler As An Option  
Updated LZ4 To 1.12.0  
Use 64 KB Pages For Anonymous Memory  
Faster CRC-32 With 4-Way PMULL  
Enabled RCU Lazy By Default  
Disabled Watermark Boosting And Proactive Compaction (Sultan)  
Removed Dynamic Memory Allocations In SELinux, kernfs And prctl (Sultan)  
Stubbed Out Binder Debug Prints (Sultan)  
Inlined finish_task_switch() And Avoided A Double Scan In detach_tasks()  
Fixes For xarray, erofs, f2fs, userfaultfd, evdev And USB Gadget

**Kernel - Platform (soc-repo):**  
Merged Qualcomm KERNEL.PLATFORM.5.0.r30-06900  
Matched The Charger Driver To HyperOS 4 Firmware  
Turned On Smart Charge In Fast Charge Modes  
Added Xiaomi Thermal Attributes And Multi-Charge Support  
Added A Skin Sensor With A Wake-Up Window (for our new thermald)  
Limited The Minimum Frequency A CPU Boost Can Force  
Fixed Weak Haptic Clicks  
Fixed Bluetooth Serial Port Holding Power During Sleep  
Fixed Locking In WALT, WALT Input Boost And RPMh  
Fixed USB Host Startup And USB PHY Clock In Host Mode  
Brought Back Fastmap DMA  
Fixed The Zero Copy Of glink Packets  
Retry The Shutdown Of The Modem  
Warm Reset On Panic  
Misc. Fixes

**Kernel - Modules (vendor drivers):**  
Ported All Drivers To Linux 6.12  
Updated all drivers To SM8850 (kaanapali) Drivers:

- Graphics/GPU (KGSL)
- Display And mm-drivers
- Audio
- Video
- Wi-Fi
- Bluetooth
- NFC
- EVA
- Data (dataipa, datarmnet)
- DSP, synx, spu, securemsm And mmrm

Updated Camera Driver To CAMERA.LA.4.0.r2-09800  
Reworked Goodix Touch (DMA-Safe Buffers, No Deep Idle While A Finger Moves, Charger Noise Mode)  
Restore The Touch Modes After The Touch Chip Resets  
Fixed The Touch Wake Interrupt  
Round GPU Frequency Requests And Allow Low-Load Downclock  
Restore GPU Max Frequency After A QoS Reset  
Fixed AOD When Doze Starts From A Dark Panel  
Added Xiaomi C-PHY Tuning For The Camera  
Fixed Buffer Locking In The Camera Driver  
Fixed Audio With A Slow ADSP Startup  
Fixed A Memory Leak In Wi-Fi Statistics  
Fixed Memory Map Lifetime And Offset Checks In smcinvoke  
Fixed ACD for gpu and enabled it properly  
Misc. Fixes

**Kernel - Device Trees:**  
Ported cliffs And peridot Device Trees To Linux 6.12  
Described The IOVA Ranges For 6.12 (Fixed The Reboot Loop)  
Added The IPCLite Node For synx (Fixed Camera)  
Kept The 36-Bit IOVA Limit Of The Camera ISP  
Added What WALT Needs On 6.12  
Fixed Battery Thermal Sensors  
Fixed The IR Blaster On 6.12  
Use Xiaomi C-PHY Tuning For The Wide Camera  
Described FastRPC For The SM8850 Driver  
Corrected The Panel Size  
Reserved The Last Page Of DDR Region 0  
Fixed The Haptic Brake Patterns

**Rom:**  
Latest Synkaeon android 17 QPR2 sources  
my set of growing unique never seen on any rom features (like back recents gestures)
