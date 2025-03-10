# Instrument

## Connection between Datalogger and computer

**Difference between SC32B and SC932A**

The SC932A is frequently used with a short range modem to communicate across a 4-wire, unconditioned dedicated line. [Source](https://s.campbellsci.com/documents/us/manuals/sc932a.pdf)

The SC32B provides a direct interface between the CS I/O port on a Campbell Scientific datalogger and the RS-232 port on a computer.[Source](https://www.mtncom.net/store-files/spec-sheets/Campbell%20Scientific/On-SiteDataStorageandRetrieval/Direct%20Connect/SC32B%20Optically%20Isolated%20RS-232%20Interface.pdf)

The DB9 RS-232 port is configured as Data Communications Equipment (DCE) for direct cable connection to Data Terminal Equipment (DTE). Most computers are configured as DTE. For connection to DCE devices such as modems, the SC932 or SC932A should be used in place of the SC32B. [Source](https://www.mtncom.net/store-files/spec-sheets/Campbell%20Scientific/On-SiteDataStorageandRetrieval/Direct%20Connect/SC32B%20Optically%20Isolated%20RS-232%20Interface.pdf)

![image](https://github.com/user-attachments/assets/89fe4ad2-0090-43f3-8d62-663b7a5ff817)

SC32B with included 10873 and SC12 cables (other items sold separately) [Source](https://www.campbellsci.com/sc32b)

Two cables (SC12 CS I/O Data Cable and 10873 Serial Data Cable) are shipped with the SC932A. The SC12 cable connects the SC932A to the data logger, and the 10873 cable connects the SC932A to the RS-232 DCE device. An SC12R-6 cable (purchased separately) may be used instead of the SC12 cable if a longer cable is required. [Source](https://www.campbellsci.com/sc932a)

## Memory card and storage of CR5000

The CR5000 was designed with an integrated PCMCIA slot that accepts CompactFlash (CF) memory cards up to 2 GB for stand-alone data collection ([Reference](https://www.campbellsci.com/cr5000)). This capacity was later upgraded to support writing high-frequency time-series data to CF cards, allowing the use of CF cards up to 16 GB with Campbell Scientific CR1000, CR3000, and CR5000 dataloggers ([2012](https://s.campbellsci.com/documents/us/technical-papers/write-high-frequency-data-to-cf-cards.pdf)).  

However, in practice, despite supporting CF cards up to 16 GB, the **usable memory space remains limited to 2 GB**. This means that regardless of the card size (> 2 GB), only 2 GB will be available for data storage.

# Data

<a name="Fig_example_ts"></a>

![image](https://github.com/user-attachments/assets/d91fc2f1-08dd-4f97-b4a7-052ecf1cb75c)

Fig 1. An example of **ts.dat**.

## The first line of ts.dat

In the first line of the ts.dat data file ([Fig 1](#Fig_example_ts)), each field represents different information about the file. Here’s the explanation for each:

1. "TOA5": Specifies the file format version. TOA5 is a standard output format used by Campbell Scientific.
2. "12066": This is the serial number or unique identifier of the data logger, representing the specific device.
3. "CR3000": The model of the data logger, indicating that the data was collected using a CR3000 model.
4. "12066" (repeated): Usually a repeated device identifier, likely included for formatting consistency.
5. "CR3000.Std.31": The firmware or operating system version of the logger, showing the specific firmware version used for data collection.
6. "CPU.CR3": The program file name and path, indicating the control program the logger ran during data collection. This name includes a date (20200817), showing when the program was created or configured.
7. "50680": The CRC checksum of the program compiled on the logger. This value is used to verify data integrity.
8. "ts_data": The table name, indicating the type of data in the file. Here, "ts_data" represents the name of the data table or the type of data collected, often related to data type or sampling frequency.

This header line provides essential metadata, helping users or data processing software understand the file’s origin and context for easier interpretation.

## "agc" in ts.dat

agc: The cleanness of the sensor mirror. It is mostly between 50-60. If it is higher, it may need to be removed. 

AGC typically stands for Automatic Gain Control (自动增益控制). It is a parameter in infrared gas analyzers (such as the Li-COR Li-7500 or Li-7200) that indicates the gain level during signal detection. The AGC value can be used to assess the cleanliness of the sensor's optical path. If the AGC value is high (typically exceeding 70% or 80%), it may indicate that the optical path is affected by dust, raindrops, or other contaminants, requiring cleaning. Therefore, AGC is an important quality control indicator used to ensure the accuracy and reliability of flux data.

## The column of raw flux.dat

For the raw flux.dat, starting from the "Rad_short_up_avg" column, all subsequent columns were originally sampled at half-hour, whereas the preceding columns were originally sampled at 10 Hz.


## Difference between flux.dat and ts.dat

**1. Flux Files (flux.dat)**
- Processed and averaged flux data (e.g., 30 min or 1 hr).  
- Contains CO₂, CH₄, H₂O fluxes, energy fluxes, and meteorological data.  
- Easier post-analysis & sharing (ready-to-use results). 
- Real-time monitoring & quality control (detect instrument issues). 

**2. Ts Files (ts.dat)**
- Raw high-frequency data (e.g., **10 Hz or 20 Hz**).  
- Includes wind speed, temperature, humidity, and gas concentrations.  
- Used for flux recalculations, eddy covariance analysis, and turbulence studies.  
- Required for EddyPro to compute fluxes.  

# Data Processing
## LoggerNet -> File Format Convert: Bale

A "Bale" is a block of data. Used for dividing large files into smaller ones for easier processing, transfer, and storage (long-term data management and storage-limited projects). Each bale typically contains a fixed time interval of data (e.g., **10 min or 1 hour**).  

### Why Use Bales?

1. Easier Data Management. Enables faster searches for specific time periods without processing a huge file.  
2. Efficient Data Transfer. Supports resume capability, allowing interrupted transfers to restart from the last successful point.  
3. Minimizes Data Loss Risk. If one file is corrupted, other data remains intact. Easier to recover and reprocess specific data segments.  
4. Faster Data Processing. Smaller files load and process more efficiently, avoiding crashes in software handling large datasets. Enables parallel computing, improving performance in big data and climate studies.  