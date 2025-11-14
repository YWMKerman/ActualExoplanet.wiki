# _FAQ — From Beginner to Advanced_

## _This section helps you understand the fundamentals of After-Expand, including installation, scientific basis, and common technical questions._

![ASS-Expand](https://github.com/user-attachments/assets/36dd2f12-e81b-474e-8d6c-48dfc318221f)
***

### _

**Q: Can I run Kerbal Space Program and After-Expand on Android, HarmonyOS, or iOS devices?**_

A: No.
_Kerbal Space Program is a PC game designed for Windows, Linux, and macOS._
_Mobile platforms such as **Android** / **iOS** / **HarmonyOS** cannot run the original KSP or its mods._

***

### **_Q: Where does After-Expand get its planetary data?_**

A: All data is sourced from real astronomy databases, such as:
- Wikipedia
- exoplanet.eu
- NASA Exoplanet Archive

_None of the parameters (mass, semi-major axis, stellar data, etc.) are obtained from random search engines._
_Everything is based on publicly documented scientific data._

***

### **_Q: How do I install the mod?_**

- _1. Open your KSP installation folder_
- _2. Enter the GameData directory_
- _3. Extract the downloaded mod archive (7-Zip recommended)_
- _4. Copy the contents from the archive’s GameData folder into your game’s GameData folder_

Installation complete.

***

### _**Q: Why can’t After-Expand have SpaceEngine-level 128K textures?**_

**Because:** SpaceEngine’s 128K Earth = NASA satellite imagery  These are real, ready-made datasets.
All exoplanet textures in After-Expand are:
- Fully fictional
- Handmade
- Designed based on temperature, composition, and physical reasoning

Creating 8K textures is already a reasonable balance between:
- Art workload
- File size
- Player download burden

Using 16K–128K handcrafted textures would be a disaster in both production time and storage.

_**realistic estimate:**_
A single fictional 128K planet texture would cost $1120–$4200 United States Dollar in professional labor, GPU rendering time, and artistic work.
It is not feasible and not necessary.

***

### **_Q: Are the stellar distances in After-Expand real?_**

A: Yes. All stellar distances are 1:1 real-world values.

**_Examples:_**
- TRAPPIST-1 ≈ 40 light-years
- HD 10180 ≈ 127 light-years
- Proxima Centauri ≈ 4.25 light-years

_These are authentic astronomy distances—not fictional or simplified._
_To help visualize scale:_

_**Voyager 1**_
(As of 2025-11-14)
- Distance: 169.6852 AU
- Speed: 17 km/s
- Launched: 1977 

**_At 17 km/s, the time needed to reach TRAPPIST-1:_**
≈ _**718,521,240 years**_
(~718 million years)

That is the meaning of “40 light-years”.

***

### **_Q: Why are Hot Neptunes / Hot Jupiters blue, while colder giants appear yellow or white?_**

**_This follows the Sudarsky gas-giant classification:_**

**Class III (Hot)**

- No water vapor clouds
- No ammonia clouds
- Mostly hydrogen & helium

**_→ Strong Rayleigh scattering_**

_**→ blue to deep blue**_

**Class II**

- Water clouds present

**_→ white or gray_**

**Class I (Cold)**

- Ammonia clouds

_**→ warm yellow / pale brown (Same as Jupiter and Saturn)**_

***

### _**Q: Why does the star sometimes appear “dark” or “not glowing” in the Tracking Station?**_

_**This is a known distance-related rendering artifact in Kopernicus.**_
_**Symptoms include:**_
- _SunFlare not rendering_
- _Dim planets_
- _“Star not glowing” from far away_
- _Incorrect heat values during extreme map zoom_

These effects are purely visual.
Once your vessel physically approaches the star, everything returns to normal.

There is currently no fix.

***

### **_Q: Why is After-Expand incompatible with Principia?_**

**Because:**
**Principia uses full n-body gravity simulation.**
After-Expand adds:

- Dozens of stellar systems
- Many planets
- Numerous moons

**N-body interactions across so many systems cause:**

- Extreme CPU load
- Severe lag (no matter if your CPU is a Ryzen 9 9950X)
-Long-term orbital chaos
-Planets drifting away or colliding after a few decades

**Therefore:**

Principia compatibility is impossible

unless you want your exoplanet systems to fall apart rapidly.

***

### _**Q: Why is installing AfterExpand so cumbersome in the RealSolarSystem environment?**_

A: Because the early development of RealSolarSystem was quite limited and poorly structured. In its initial versions, it strictly restricted the appearance of any celestial bodies that did not actually exist in our Solar System. In other words, only real, historically known Solar System objects were allowed, and all other planets or stars were automatically blocked.
As a result, there are two possible ways to install AfterExpand under RealSolarSystem:

- Direct replacement – simply copy and overwrite the existing files.
- Manual configuration – manually edit the restricted configuration files to allow additional celestial bodies to appear.
