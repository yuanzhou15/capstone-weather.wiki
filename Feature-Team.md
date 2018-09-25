# Currently, all of our data is being stored portably on a 2TB HDD and on a remote computer at CCNY.

Used: 731GB/2TB (as of 9/18/2018)

## HDD Folders

The folders stored in the HDD are labeled as follows:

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