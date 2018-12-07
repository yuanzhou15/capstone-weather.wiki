# All the data is locally stored on a 2TB HDD and only final versions of the files are stored on the WPROJ computer for the "Algorithm Team" to use.  

Used: 731GB/2TB

## Quick Overview

Our project consists of gathering a lot of raw data over a south-east region of the United States.  
Using resources available to us like Brian (Radar), Paul (Satellite), and NOAA-NAMANL, this team  
came together and decided that there was no possible way to work with multiple years of hourly  
data. So, it was decided early on that only hourly data from the year 2017 was going to be gathered.  
As well as, a domain of 31N-41N and 102W-82W gave us a nice relatively flat part of the world.  

## Getting the data

### Radar

Brian was kind enough to give us the data processed and cropped to 31N-41N and 102W-82W.  
This "radar" data, as it will be called from now on, was given to us as ".dat" files.  
A nice python script in the readme.txt on how to read the data in was also given to us.  
The name of the files contained the month, day, and hour information of the file but  
I re-wrote the filenames to be "rad.yyyymmddhh.dat" for format consistency with the other  
data resources.  

Important:  
import numpy as np  
dims = (126,201)  
data = np.fromfile(path+filename,dtype='int16',count=-1,sep='')  
data = np.reshape(data,dims)  

The little bit of code above summarizes the extent of how to read in the ".dat" radar files.  
Using numpy and the data dimensions given to us by Brian, it was possible to reshape the 1D  
array of 24,321 elements into a 2D array of 126 rows and 201 cols. Once the data is in the  
correct shape, playing with it was easy. The value at each point represented the amount of  
rainfall in mm/hr that was accumulated over the last hour (previous file).  

### Satellite

Paul was kind enough to get us goes13 satellite images for roughly 28N-45N and 112W-80W.  
This was a bit outside of the desired 31N-41N and 102W-82W domain agreed upon so, some  
further pre-processing on our part needed to be done. Nevertheless, the data came in as  
".nc" files and the original name format included an extra bit of a data: "band_##".  
What are bands you might ask and why are they relevant? Well- in this particular case  
it is easier to just view the different bands as different types of "cameras" on the satellite.  

Important:  
band_0 = A very high resolution RGB image of the slightly bigger domain AKA Visible image.  
         Cloud cover and surface features during the day, smoke, etc.  
band_1 = Shortwave window - Low cloud/fog, fire detection, winds, etc.  
band_2 = Water vapor - Upper-level water vapor, winds, etc  
band_3 = Longwave window - Surface or cloud-top temperature, precipitation, etc.  
band_5 = NA  
band_6 = CO2 band: Cloud detection, etc.  

Each band comes in slightly different 2D array sizes but they are all over the same "slightly"  
bigger domain than what was decided on. Since, the size of the band_0 images are huge, we have  
opted to not use it for model training anytime soon.  

Important:  
from netCDF4 import Dataset
nc = Dataset(filepath, 'r') # "opening" the satellite data file  
data = nc.variables['data'][0][:] # extracting the data we want from the file  
lat = nc.variables['lat'][:] # extracting the lat we want from the file  
lon = nc.variables['lon'][:] # extracting the lon we want from the file  
nc.close() # closing the file after opening using it

Now we can easily open up any ".nc" file we want using netCDF4's -Dataset library. Taking a quick  
look at the code, we can see that we are able to extract the data, lat, and lon, arrays of the  
file by using keywords in the raw .nc file format. The lat and lon arrays are needed since we  
need to do some slight pre-processing and cropping so that the images lie somewhere between  
31N-41N and 102W-82W. (similar to the radar images)  

### Model Data

The model data that was used during this project came from:  
https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/north-american-mesoscale-forecast-system-nam  
It came from the 2017 NAM Analyses set (NAM-ANL). After submitting a ticket in for the data and  
the specified range and frequency of the files(hourly), NOAA responded with an email that  
contained a link to the download. 500GB+? hold up... what!? The link had an expiration date  
(1 week later) and a 2TB HDD had to be bought to store all the data in a local place. The  
files came in ".grb2" and ".grb" file types. This meant that a special python package had to  
be installed to deal with it. It was "pygrib".  

Important:  
the size of the data arrays for every feature of every file came in as (614, 428).  
Corner lat lon  
(1,1)     12.190N, 133.459W  
(1,428)	  54.564N, 152.878W  
(614,428) 57.328N, 49.420W  
(614,1)	  14.342N, 65.127W  

Similar to the satellite images, the data came in way bigger than expected (entire NA).  
Each .grb file for every hour of the entire year of 2017 contained 20ish features at  
multiple elavations. Basically everyfile was actually an array of size (400+,614,428).  
Where the first dimension was a seperate feature. Some features included: Soil Temperature,  
Temperature at various altitudes, Relative Humidity, Specific Humidity, Lightning, Snow.  
This meant that a ton of pre-processing had to be done and we were way over the limit of  
possible features.  

The folders stored in the HDD are labeled as follows:

MODEL DATA:  

/data_mod (508 GB, 7180 files) contains the ".grb" and ".grb2" files for the NAM-ANL model data.  
/data_mod_mrh_npy_256x256 (1.7 GB, 7180 files) RELATIVE HUMIDITY NPY.  
/data_mod_mrh_png_256x256 (1.7 GB, 7180 files) RELATIVE HUMIDITY PNG.  
/data_mod_msh_npy_256x256 (1.7 GB, 7180 files) SPECIFIC HUMIDITY NPY.  
/data_mod_msh_png_256x256 (1.7 GB, 7180 files) SPECIFIC HUMIDITY PNG.  
/data_mod_tem_npy_256x256 (1.7 GB, 7180 files) SURFACE TEMPERATURE NPY.  
/data_mod_tem_png_256x256 (1.7 GB, 7180 files) SURFACE TEMPERATURE PNG.  
/data_mod_vis_npy_256x256 (1.7 GB, 7180 files) VISIBILITY NPY.  
/data_mod_vis_png_256x256 (1.7 GB, 7180 files) VISIBILITY PNG.  

RADAR DATA:  

/data_rad (398 MB, 7857 files) contains the ".nc" files for the radar data.  
/data_rad_npy_256x256 (1.94 GB, 7857 files) RADAR DATA NPY.  
/data_rad_png_256x256 (56.1 MB, 7857 files) RADAR DATA PNG.  
/data_rad_png_256x256_R (221 MB, 31428 files) RADAR DATA ROTATED PNG.  
/data_rad_raw (213 MB, 10 folders, 20 files) contains all the radar data with sub-folders 2008-2017 filled with ".tar" files.  

SATELLITE DATA:  

/data_sat (119 GB, 6 folders, 9177 files) contains only the satellite data at 00:15 with sub-folders for each band.  
/data_sat_1_npy_256x256

    /satdata (198GB) contains all of the satellite data given to us by Paul.  
    /raddata (379MB) contains all of the radar data given to us by Brian.  
    /moddata (509GB) contains all of the model data obtained from the NOAA-NAMANL data set.  


    


    

    /correlate (14.1GB) contains radar and satellite data from 1800-2300 UTC

        /raddata (95.9MB) entire 2017

        /satdata (14GB) entire 2017 no band_01

    /feature (357MB) contains features extracted from the moddata folder 1800-2300 UTC in ".npy" format

        /relative-humidity-2m (119MB) array (13999,)

        /total-cloud-cover (119MB) array (13999,)

        /total-precipitation (119MB) array (13999,)

        latlons.npy contains a numpy array of size (2, 13999) that corresponds to the latitude and longitude of the feature arrays above, just incase we need it

    /moddata (86.7GB) 

        https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/north-american-mesoscale-forecast-system-nam

        NAM_218_2017 data for the entire North American Region (contains 400+ features in .grb2)

        BAND: 0 (current measurement 1800 UTC)

              1 (accumalated +1HR ago) 

              2 (accumalated +2HR ago)

              3 (accumalated +3HR ago)

              6 (accumalated +6HR ago)
       
        /modnpy this folder contains all the extracted and cropped features of /modgrb  
            Each folder should contain .npy files which can be load using np.load("filename.npy")  
            Once loaded an array of size (3,13998) should be returned.  
            The first element data[0] is the data.  
            data[1] is the latitude.  
            data[2] is the longitude.  
            /precipitation-convection  
            /precipitation-total  
            /radar-reflectivity  
            /relative-humidty  
            /temperature-soil-2m  
            /temperature-surface  
            /visibility-surface  
            /visibility-cloud-top  

    /raddata (379MB)

        radar data that has been previously processed and cropped to 31N-41N, 82W-102W by Prof. Brian

        units are in mm/hr

    /satdata (198GB)

        /band1 (158GB) contains only band_01 images

        satellite images that have been given to us by Paul

        BAND: 1 (high resolution image, large files)