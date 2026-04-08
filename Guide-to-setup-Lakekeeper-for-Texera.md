This guide explains how to set up Lakekeeper, the Iceberg REST catalog used by Texera for storing workflow results and statistics. For the broader context, see [Issue #4126](https://github.com/apache/texera/issues/4126) and it's sub-issues.                                                               
                                                                                                                                             
  ## Prerequisites
                                                                                                                                             
  - Already know how to setup Texera                                                                                                         
  - **macOS or Linux** — Lakekeeper does not publish Windows binaries
  - A running PostgreSQL instance (the same one Texera uses is fine)                                                                         
  - An accessible S3 Bucket
  - The AWS CLI (`awscli`) installed
                                                                                                                                             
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
                                                                                                                                             
  ## Step 3: Configure the Bootstrap Script
                                                                                                                                             
  Edit the **User Configuration** section at the top of `bin/bootstrap-lakekeeper.sh`.

  First, set the PostgreSQL connection URLs used by Lakekeeper:
                                     
  ```diff                                                                                                      
  -LAKEKEEPER__PG_DATABASE_URL_READ=""
  -LAKEKEEPER__PG_DATABASE_URL_WRITE=""                                                                                                      
  +LAKEKEEPER__PG_DATABASE_URL_READ="postgres://<user>:<urlencoded_password>@<host>:5432/texera_lakekeeper"
  +LAKEKEEPER__PG_DATABASE_URL_WRITE="postgres://<user>:<urlencoded_password>@<host>:5432/texera_lakekeeper"
  ```           

  If you have customized storage-related values in `common/config/src/main/resources/storage.conf` (for example, the bucket name, S3 endpoint, or MinIO credentials), update the default values after `:-` in the corresponding `STORAGE_*` settings below so they stay consistent with `storage.conf`.

  ```bash
  # Storage settings — must stay in sync with storage.conf
  # if needed, update the default values after `:-` to match storage.conf
STORAGE_ICEBERG_CATALOG_REST_URI="${STORAGE_ICEBERG_CATALOG_REST_URI:-http://localhost:8181/catalog}"
STORAGE_ICEBERG_CATALOG_REST_WAREHOUSE_NAME="${STORAGE_ICEBERG_CATALOG_REST_WAREHOUSE_NAME:-texera}"
STORAGE_ICEBERG_CATALOG_REST_REGION="${STORAGE_ICEBERG_CATALOG_REST_REGION:-us-west-2}"
STORAGE_ICEBERG_CATALOG_REST_S3_BUCKET="${STORAGE_ICEBERG_CATALOG_REST_S3_BUCKET:-texera-iceberg}"
STORAGE_S3_ENDPOINT="${STORAGE_S3_ENDPOINT:-http://localhost:9000}"
STORAGE_S3_AUTH_USERNAME="${STORAGE_S3_AUTH_USERNAME:-texera_minio}"
STORAGE_S3_AUTH_PASSWORD="${STORAGE_S3_AUTH_PASSWORD:-password}"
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
