# task

## MySQL Configuration (Stateful & Persistent)


1.  **`pv.yml` (PersistentVolume):**
    *   Defines an NFS Volume pointing to server `192.165.56.119` at the path `/exports`.
    *   It has a storage capacity of `1Gi`.
    *   The `accessModes` are set to `ReadWriteMany`, which is required by the NFS setup.

2.  **`pvc.yml` (PersistentVolumeClaim):**
    *   Creates a claim named `mysql-pvc` requesting `1Gi` with `ReadWriteMany` access.
    *   It explicitly binds to the defined PV via `volumeName: myapp-pv`.

3.  **`mysql-service.yml` (Service):**
    *   Defines a Headless Service (`ClusterIP: None`) named `mysql-service`.
    *   It targets pods labeled `app: mysql` on port `3306`.

4.  **`mysql-secret.yml` (Secret):**
    *   Stores connection credentials securely (Base64 encoded)
    *   ‍‍``` echo -n "text" | base64 ```

5.  **`mysql.yml` (StatefulSet):**
    *   Manages the MySQL deployment named `mysql` with **1 replica**.
    *   Uses image `mysql:9.6.0`.
    *   Configures environment variables from the `mysql-credentials` Secret.
    *   Mounts the persistent volume to `/data` for data durability.

## Nginx Web Server Configuration (Scalable & Exposed)


1.  **`nginx-deployment.yml` (Deployment):**
    *   Manages 2 initial replicas of the Nginx application.
    *   **Resource Management:** Requests `100m` CPU / `128Mi` Memory, with limits set to `250m` CPU / `256Mi` Memory.
    *   **Health Checks:** Includes `livenessProbe` (checks every 10s after 10s delay) and `readinessProbe` (checks every 5s after 5s delay) on port 80.

2.  **`nginx-service.yml` (Service):**
    *   Exposes the Nginx pods using a **`NodePort`** type service named `nginx-service`.
    *   The external access port on any cluster Node is set to **`30080`**.

3.  **`nginx-hpa.yml` (HorizontalPodAutoscaler):**
    *   Targets the `nginx` Deployment.
    *   **Scaling Range:** `minReplicas: 2`, `maxReplicas: 5`.
    *   **Scaling Metric:** Adjusts replica count to maintain an average CPU utilization of **70%**.
  
## NFS Server

* SHARED_DIRECTORY=/exports: The main directory defined inside the container as the shared path (Export Path).

* PERMITTED=192.168.56.0/24: Specifies that only clients with IP addresses in this range (Subnet) are allowed access to the share.

* READ_ONLY=true: This setting is interesting; it only allows clients to read and blocks write capabilities.

* SYNC=true: Changes are written synchronously to disk to ensure data persistence.

### Storage Management (volumes):

* Host Path: /opt/nfs/share

* Inside Container Path: /exports (this path is the same as SHARED_DIRECTORY).

* network_mode: host: The container directly uses the host machine’s network interfaces, which is often recommended for NFS to avoid NAT/Port Mapping issues.
