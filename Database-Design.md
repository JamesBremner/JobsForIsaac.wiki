# JOBS

| Name | Description |
|---|---|
ID | Unique ID number assigned by application when Job first entered
TIME | Date/Time when job created
START | Date/Time job will start ( entered by user? )
ASSIGN | ID of employee assigned to job

Surely we need a way to enter a brief description of the job ( e.g. "new roof for Mrs Brown" )?

# PARTS
| Name | Description |
|---|---|
ID | Unique ID number assigned by application when part first entered
JOB | ID of job that this is part of
START | Planned start date of this job part ( entered by user? )
END | Date job part ended ( entered by user? )
MATERIAL |  ID of material  ( will there be more than one material per job part? )

# EMPLOYEES

| Name | Description |
|---|---|
ID | Unique ID number assigned by application when employee first entered
BARCODE |  ( is this a number? How is it entered? )
FIRST | name
LAST | name
CELL | phone number
HOME | phone number

# MATERIALS

| Name | Description |
|---|---|
ID | Unique ID number assigned by application when material first entered
BARCODE |  ( is this a number? How is it entered? )
SUPPLIER | ( is this a freeform text typed by user, or id in a table of suppliers? )
BOUGHT | Units bought
STORED |  Where stored (including at employee) 
INVENTORY | Units
USED | ???
ORDER | Units to be ordered

Should we not have a column where the material is described ( e.g. 2 by 4 by 8 lumber  )?

# VEHICLES

| Name | Description |
|---|---|
ID | Unique ID number assigned by application when vehicle first entered
PLATE |
MAKE |
MODEL |
COLOR |
DRIVER | Employee ID driving the vehicle

# HISTORY

| Name | Description |
|---|---|
TABLE | JOBS or PARTS or EMPLOYEES or ...
COLUMN | Column number in table
DATE | Date / Time the table column was entered or  modified
CONTENT | The column contents that were entered



