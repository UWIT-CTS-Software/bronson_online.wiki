At least once or twice a semester, the schedule that drives Checkerboard will need updated. There is currently no API built to do this, so you will have to manually export the data, reformat it, and aggregate the data subsets into a single file.

This page details two main ways to update the schedules from 25live. One through the source code and one through the built-in admin tools if database access is limited.

## Exporting Data From 25Live
Data can only be exported from 25Live as an Excel file for a single day. As a result, the first step is to grab enough data to represent a week's worth of scheduling. To do so, follow this procedure:
1. Navigate to [25Live](https://25live.collegenet.com/pro/uwyo#!/home/dash)
2. Sign in as clrmtech (you will need the login info from leadership staff)
3. Click "More" in the top righthand corner, then click reports
4. There should be a starred report titled "Daily Room Sheet". If it is not already selected, click on it
5. There should now be a panel in the middle of the window prompting you to select a handful of options with a "Run Report" button.
6. Select the following options before running the report:
> * "Format Option" must be set to "Excel"
> * "Delivery Option" must be set to "View this report now"
> * "Report Date" must be set to the most recent Monday
> * "Location Search" must be set to "CTS Room Search - Updated"
> * "Hide Unused Locations" must be set to "No"
> * "Show Divided Activity" must be set to "No"
7. Click "Run Report". After a delay, you will receive an Excel file titled 1$<some long number>.xlsx
8. Import the downloaded file into the spreadsheet software of your choice. It is necessary that this software can export/download as a .csv
9. Once the file is imported, ensure that the date listed at the top is the same as the date you chose when exporting the file
10. Export or download the file as a .csv file
11. Title this file "schedule_M.csv"
12. Repeat steps 6-11 for the remaining days of the work week. If it is imperative that the weekend is included, you will need to modify the Python code to handle the extra files.
> * NOTE: The files you should end up with are "schedule_M", "schedule_T", "schedule_W", "schedule_R", and "schedule_F"

## Uploading through Admin Tools

**At this point, there is a fork in the process, if you intend to update the files inside of the data directory, skip ahead to the data directory section. If you are intending to upload the files through Bronson, keep going.**

13. It is recommended to set the Alias table from within Admin Tools prior to uploading the 25Live reports, you can still upload a new schedule but many rooms will be discarded and will Checkerboard will not yield accurate results.
14. Open Bronson and navigate to the Admin Tools page and select 'Database Editor'
15. Click the 'Upload Room Schedule' Button to open the upload modal.
16. Drag and drop the five files for each weekday.
>* Note, Bronson will not accept anything that is not titled "schedule_<WEEKDAY_LETTER>.csv" exactly, the upload button will only enable once five acceptable files are dropped in the window.
17. Click 'Upload', check the warning to ensure most of the rooms in Bronson are being handled. For reference, at the time of writing this there are approximately 390 rooms inside of Bronson's database and around 30 rooms that do not get updated because they are not present in 25Live. In addition, there are many rooms that are in 25Live that are not in Bronson for good reason, such as offices and storage spaces. 

## Updating the data directory.

13. Move this file into the /src/ directory in Bronson.
14. After successfully running process-csv.py following the collection of the daily files, there will now be five files named "roomConfig_X.csv" where X is the day of the week.
15. Run aggregate_schedules.py. This will overwrite the existing roomConfig_agg.csv file in /data/

If the database is already populated, you will need to truncate the rooms table and reinitialize the server. (Be aware, this will dump any other data stored in a room's record). This will change as soon as possible by adding admin tooling to overwrite the schedule element exclusively.