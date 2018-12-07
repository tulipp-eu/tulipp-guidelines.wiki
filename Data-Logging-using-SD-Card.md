## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 33 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Audience (Category) | System architect, Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | Data Logging, FAT, SDCard |

## Guideline advice
If process data needs to be stored (e.g. for post processing or verification) you can use the SD Card as a non volatile storage.

## Insights that led to the guideline
Taking on camera calibration forced us to store image information for post processing. Therefore, a method for storing was needed. Research led us to the following guide:
https://embeddedcentric.com/data-logging-using-sd-cards/

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Firstly, we need FatFs. This is a generic FAT/exFAT filesystem module for small embedded systems. More information can be found here:
http://elm-chan.org/fsw/ff/00index_e.html

The examples below were developed as part of an application run in a standalone environment, i.e. no OS running underneath.

**1.** The corresponding file is included with:
`#include "ff.h"`

**2.** Afterwards, an instance of type file system associated with the SD card needs to be declared:
`FATFS fs;`

**3.** Also, an instance of a type file needs to be created:
`FIL file1;`

**4.** In addition, we declare a variable which is used to hold the return value of the FatFs APIs:
`FRESULT result;`


**5.** Before we can open a file, we first need to initialize the SD Card by using _f_mount_:
```
result = f_mount(&fs, Path, 1);
if (result != 0) {
   xil_printf("Mounting failure: %d\r\n", result);
   return XST_FAILURE;
}
```
Path refers to a string pointer, containing the logical drive number:
`const TCHAR *Path = "1:";`
We furthermore check the return value of _f_mount_, so we can derive possible errors. The corresponding error codes can be found on the FatFs site.

**6.** Now we can continue by opening the file with _f_open_:
```
result = f_open(&file1, "1:/L_img.txt", FA_CREATE_ALWAYS | FA_WRITE);
if (result != 0) {
   xil_printf("Opening failure %d\r\n", result);
   return XST_FAILURE;
}
```
"L_img.txt" specifies the name of the file, while the third parameter specifies the method of access. In this example, the file is created (first discared if existing) and WRITE-only.

**7.** Writing to the file is done with the _f_write_ command:
```
result = f_write(&file1, (unsigned char*) ADDRESS, DATA_SIZE, &count);
if (result != 0) {
   xil_printf("Writing failure!\r\n");
   return XST_FAILURE;
}
```
ADDRESS is the pointer to the Array to be written. DATA_SIZE specifies the number of bytes to be written to the file, while count (unsigned integer) is used to count the already written bytes.

**8.** Finally, the file needs to be closed, which is done by using _f_close_:
```
result = f_close(&file1);
if (result != 0) {
   xil_printf("Closing failure\r\n");
   return XST_FAILURE;
}
```

## Instantiation of the recommended implementation method in the reference platform  

## Evaluation of the guideline in reference applications
The guideline was used to save two images, each of the size 1024x768x2 Bytes, which equals 3 Mb. The storing process took around ~500ms, running on the ZYNQ UltraScale+.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2333)  

## Related guidelines
none  
