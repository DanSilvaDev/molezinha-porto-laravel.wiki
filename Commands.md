Available Commands: 

#Make Commands

 * # molezinha:make:container 
    * Description: Create Container folders structured 
    * Arguments: Container Name

 * # molezinha:make:model     
    * Description: Create the Model Class inside the container specified 
    * Arguments: ContainerName, ModelName
    * Options: --pivot
    
 * # molezinha:make:migration
    * Description: Create Migration File inside the Container Specified.
      * If the container do not exists, it create the container folders structure first,
      and then place the migration file inside. 
      * If only the folder does not exists, creates it and the place the file inside.
    * Arguments:
        - Container: The Container Name - Only the Name, don't need to put the path
        - Name: The Migration File Name
    * Options:
        - --create: The Table to be created
        - --table: The Table to be Migrated
    * Usage Example:
        -  ``` php artisan molezinha:make:migration MyContainerName MyMigrationFile ```
        -  ``` php artisan molezinha:make:migration MyContainerName MyMigrationFile --create=newTableName  ```
        -  ``` php artisan molezinha:make:migration MyContainerName MyMigrationFile --table=tableName  ```