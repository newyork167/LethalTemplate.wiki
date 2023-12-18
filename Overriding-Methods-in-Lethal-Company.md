```csharp
namespace LethalTemplate.Patches
{
    [HarmonyPatch]
    internal class HUDManagerPatch
    {
        [HarmonyPrefix]
        [HarmonyPatch(typeof(HUDManager), "PingScan_performed")]
        private static bool OnScan(HUDManager __instance, InputAction.CallbackContext context)
        {
            GameObject ship = GameObject.Find("/Environment/HangarShip");
            Console.WriteLine($"Ship position: {ship.transform.position}");

            return true;  // return true to stop execution of HUDManager.PingScan_performed
        }
    }
}
```

The following can be used if it is a non-void method

Original Method:

```csharp
public string SetClock(float timeNormalized, float numberOfHours, bool createNewLine = true)
{
	int num = (int)(timeNormalized * (60f * numberOfHours)) + 360;
	int num2 = (int)Mathf.Floor((float)(num / 60));
	if (!createNewLine)
	{
		this.newLine = " ";
	}
	else
	{
		this.newLine = "\n";
	}
	this.amPM = this.newLine + "AM";
	if (num2 >= 24)
	{
		this.clockNumber.text = "12:00 " + this.newLine + " AM";
		return "12:00\nAM";
	}
	if (num2 < 12)
	{
		this.amPM = this.newLine + "AM";
	}
	else
	{
		this.amPM = this.newLine + "PM";
	}
	if (num2 > 12)
	{
		num2 %= 12;
	}
	int num3 = num % 60;
	string text = string.Format("{0:00}:{1:00}", num2, num3).TrimStart('0') + this.amPM;
	this.clockNumber.text = text;
	return text;
}
```

To replace the clock with an entirely different string:

```csharp
namespace LethalTemplate.Patches
{
    [HarmonyPatch]
    internal class HUDManagerPatch
    {
        [HarmonyPrefix]
        [HarmonyPatch(typeof(HUDManager), "SetClock")]
        public static bool SetClock(ref string __result, float timeNormalized, float numberOfHours, bool createNewLine = true)
        {
            __result = "TIME TO GET FUNKY";  // __result will be the return value of the original method.
            
            return false;
        }
    }
}
```