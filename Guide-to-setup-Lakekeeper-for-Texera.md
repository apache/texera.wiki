This guide explains how to set up Lakekeeper, the Iceberg REST catalog used by Texera for storing workflow results and statistics. For the broader context, see [Issue #4126](https://github.com/apache/texera/issues/4126) and it's sub-issues.                                                               
                                                                                                                                             
  ## Prerequisites
                                                                                                                                             
  - Already know how to setup Texera                                                                                                         
  - **macOS or Linux** — Lakekeeper does not publish Windows binaries
  - A running PostgreSQL instance (the same one Texera uses is fine)                                                                         
  - LakeFS + MinIO running locally (see [Setup the LakeFS+MinIO locally](https://github.com/apache/texera/wiki))
                                                                                                                                             
  ## Step 1: Install Lakekeeper
                                                                                                                                             
  **macOS / Linux:**

  ```bash
  brew install lakekeeper
  ```

  Verify the installation:

  ```bash
  lakekeeper --version
  ```
                                                                                                                                             
  > Alternatively, download a pre-built binary from the https://github.com/lakekeeper/lakekeeper/releases and place it on your $PATH.        
  Pre-built binaries are available for macOS ARM64, Linux x86_64, and Linux ARM64.                                                           
                                                                                                                                             
  ## Step 2: Create the Lakekeeper Database                                                                                                     
  
  Lakekeeper stores its metadata in PostgreSQL. Create the database using the SQL schema in the Texera repository:        
                   
  ```bash
  psql -f sql/texera_lakekeeper.sql
  ```
                                                                                                                                             
  ## Step 3: Configure PostgreSQL Connection URLs
                                                                                                                                             
  Lakekeeper needs read and write connection URLs for its database. Either edit them in the User Configuration section at the top of         
  bin/bootstrap-lakekeeper.sh:
                                     
  ```bash                                                                                                        
  -LAKEKEEPER__PG_DATABASE_URL_READ=""
  -LAKEKEEPER__PG_DATABASE_URL_WRITE=""                                                                                                      
  +LAKEKEEPER__PG_DATABASE_URL_READ="postgres://<user>:<urlencoded_password>@<host>:5432/texera_lakekeeper"
  +LAKEKEEPER__PG_DATABASE_URL_WRITE="postgres://<user>:<urlencoded_password>@<host>:5432/texera_lakekeeper"
  ```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
                  
  ## Step 4: Run the Bootstrap Script                                                                                                           
  
  ```bash  
  ./bin/bootstrap-lakekeeper.sh  
  ```
                                                                                                            
  The script will:

  1. Start Lakekeeper if it's not already running (on http://localhost:8181)                                                                 
  2. Bootstrap the Lakekeeper server (creates the default project)
  3. Create the texera-iceberg bucket in MinIO if it doesn't exist                                                                           
  4. Register the texera warehouse with Lakekeeper, pointing at that bucket                                                                                                            
                  
  > If you've customized values in common/config/src/main/resources/storage.conf (e.g. bucket name, S3 endpoint, MinIO credentials), you also need to update the matching STORAGE_* defaults in the script's User Configuration section, or export them as environment variables. The bootstrap script does not read storage.conf directly.                                                                                      
                  
  ## Step 5: Verify

  Check that Lakekeeper is healthy:

  ```bash
  curl http://localhost:8181/health
  ```

  You should see a JSON response with "health":"ok".                                                                                         
  
  List the warehouses:                                                                                                                       
                  
  ```bash
  curl http://localhost:8181/management/v1/warehouse
  ```

  You should see texera in the response.

  ## Step 6: Switch Texera to use the REST catalog 

  To make Texera actually use the Lakekeeper REST catalog you just set up, edit common/config/src/main/resources/storage.conf:
  
  ```diff                                                                                                                                 
    storage {                                                                                                                               
        iceberg {
            catalog {                                                                                                                       
  -             type = postgres # either hadoop, rest, or postgres
  +             type = rest # either hadoop, rest, or postgres
                ...                                                                                                                         
            }
        }                                                                                                                                   
    }            
  ```
  
  ## Done!                                                                                                                                      
  
  Lakekeeper is now ready. Texera workflows that produce Iceberg results will write to the texera-iceberg MinIO bucket via the Lakekeeper REST catalog.   
