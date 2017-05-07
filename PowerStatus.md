# ACLineStatus
```cpp
enum class ACLineStatus
{
    Unknown,
    
    Offline,
    
    Online,
};
```
The AC power status.
<dl>
  <dt>Unknown</dt>
  <dd>Unknown status.</dd>
  <dt>Offline</dt>
  <dd>The system is not connected to AC power.</dd>
  <dt>Online</dt>
  <dd>The system is connected to AC power.</dd>
</dl>

# BatteryStatus
```cpp
enum class BatteryStatus
{
    Unknown,
    
    High,
    
    Middle,

    Low,
    
    Critical,
    
    NoBattery,
};
```
The battery charge status.
<dl>
  <dt>Unknown</dt>
  <dd>Unknown status.</dd>
  <dt>High</dt>
  <dd>The battery capacity is more than 67%.</dd>
  <dt>Middle</dt>
  <dd>The battery capacity is between 34% and 66%.</dd>
  <dt>Low</dt>
  <dd>The battery capacity is between 6% and 33%.</dd>
  <dt>Critical</dt>
  <dd>The battery capacity is less than 5%.</dd>
  <dt>NoBattery</dt>
  <dd>No system battery.</dd>
</dl>

# PowerStatus
```cpp
struct PowerStatus
{
    ACLineStatus ac = ACLineStatus::Unknown;

    BatteryStatus battery = BatteryStatus::Unknown;

    Optional<int32> batteryLifePercent;

    Optional<int32> batteryLifeTimeSec;

    Optional<int32> batteryTimeToFullChargeSec;

    bool charging = false;

    bool batterySaver = false;
};
```
<dl>
  <dt>ac</dt>
  <dd>The AC power status.</dd>
  <dt>battery</dt>
  <dd>The battery charge status.</dd>
  <dt>batteryLifePercent</dt>
  <dd>The percentage of power source battery remaining.</dd>
  <dt>batteryLifeTimeSec</dt>
  <dd>The current power source battery's estimated time remaining until empty. [sec]</dd>
  <dt>batteryTimeToFullChargeSec</dt>
  <dd>The current power source battery's estimated time until fully charged. [sec]</dd>
  <dt>charging</dt>
  <dd>The status of battery charging.</dd>
  <dt>batterySaver</dt>
  <dd>The status of battery saver.</dd>
</dl>

# System::GetPowerStatus()
```cpp
PowerStatus System::GetPowerStatus();
```
Retrieves the power status of the system.
<dl>
  <dt>Return value</dt>
  <dd>The power status of the system.</dd>
  <dt>Remarks</dt>
  <dd>macOS may take > 0.1ms for retrieving the power status. Thus, an application should not call this function every frame.</dd>
</dl>

🎈 **Example**
```cpp
# include <Siv3D.hpp>

void LogPowerStatus()
{
    const String ac[3] = { L"Unknown", L"Offline", L"Online" };
    const String bt[6] = { L"Unknown", L"High", L"Middle", L"Low", L"Critical", L"No battery" };
    
    PowerStatus status = System::GetPowerStatus();
    
    Log << L"------";
    Log << L"AC: " << ac[(int32)status.ac];
    Log << L"Battery status: " << bt[(int32)status.battery];
    
    if (status.batteryLifePercent)
    {
        Log << L"🔋" << status.batteryLifePercent.value() << L"%";
    }
    else
    {
        Log << L"🔋 -- %";
    }
    
    if (status.batteryLifeTimeSec)
    {
        Log << (status.batteryLifeTimeSec.value() / 60) << L" min to empty";
    }
    else
    {
        Log << L"-- min to empty";
    }
    
    if (status.batteryTimeToFullChargeSec)
    {
        Log << (status.batteryTimeToFullChargeSec.value() / 60) << L" min to full charge";
    }
    else
    {
        Log << L"-- min to full charge";
    }
    
    Log << L"charging: " << status.charging;
    
    Log << L"batterySaver: " << status.batterySaver;
}

void Main()
{
    while (System::Update())
    {
        //
        // macOS may take > 0.1ms for retrieving the power status. 
        // Thus, an application should not call this function every frame.
        //
        if (System::FrameCount() % 100 == 0)
        {
            LogPowerStatus();
        }
    }
}
```