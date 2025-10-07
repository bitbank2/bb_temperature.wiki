## Public API
The BBTemp class exposes a few simple methods detailed below.<br>

This is the entire class definition for BBtemp:<br>

```C
class BBTemp {
    BBTemp() { _iType = BBT_TYPE_UNKNOWN; _u32Caps = 0; }
    ~BBTemp() {}
    int type(void);
    uint32_t caps(void);
    int init(int iSDA = -1, int iSCL = -1, bool bBitBang = false, uint32_t u32Speed=400000);
    int init(BBI2C *pBB);
    BBI2C *getBB() { return &_bbi2c; }
    int start(void);
    void stop(void);
    int getSample(BBT_SAMPLE *pBS);

private:
    int _iAddr;
    int _iType;
    uint32_t _u32Caps;
    BBI2C _bbi2c;
    int64_t _t_fine;
    int32_t _calT1, _calT2, _calT3; // calibration data
    int32_t _calP1, _calP2, _calP3, _calP4, _calP5, _calP6, _calP7, _calP8, _calP9, _calP10, _calP11;
    int32_t _calH1, _calH2, _calH3, _calH4, _calH5, _calH6;
    float _hts221HumiditySlope;
    float _hts221HumidityZero;
    float _hts221TemperatureSlope;
    float _hts221TemperatureZero;
    int initInternal(void);
    void readMultiple(int iRegister, uint8_t *pData, int iCount);
    double power(double base, uint8_t pow);
    void resetBMP388(void);
};
```
**type()**<br>
Returns the enumerated device type after a successful call to init().<br>
<br>
**caps()**<br>
Returns the current sensor's capabilities as a 32-bit bitfield. There are currently only three supported capabilities: BBT_CAP_TEMPERATURE, BBT_CAP_HUMIDITY, BBT_CAP_PRESSURE<br>
<br>
**init()**<br>
There are two versions of the init method - the first allows you to specify the SDA and SCL GPIO numbers for your I2C bus as well as optionally use bit banging instead of hardware I2C. If you're using an Arduino device with a default I2C bus, you can pass no parameters and it will use the default bus. The other init method takes a pointer to a BBI2C structure as the only parameter. This is more useful on Linux to share the I2C bus between multiple libraries in the same process. It assumes that the info in the BBI2C structure was previously used to initialize a handle to the I2C bus. Both methods return BBT_SUCCESS if a supported sensor is found or BBT_ERROR if not.<br>
<br>
**getBB()**<br>
Returns a pointer to the internal BBI2C structure which contains info about the I2C connection. The purpose is to be able to share the I2C bus connection info with other BitBank libraries. On Linux, exclusive access to the I2C bus through a handle needs to be shared with a mechanism like this.<br>
<br>
**start()**<br>
Starts the sensor into its active mode of collecting samples. Most temperature and humidity sensors have a fixed sample rate and can only be enabled or disabled.<br>
<br>
**stop()**<br>
Stop sample collection and put the sensor into a lower power or sleep mode.<br>
<br>
**getSample()**<br>
Retrieve the sample data and copy it into the files of the BBT_SAMPLE structure. This will not only read the data from the I2C sensor, but convert the raw sensor values into degrees celsius, humidity in percent and pressure in hPa.<br>
