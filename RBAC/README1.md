# **Kubernetes RBAC**

## **What is RBAC? (Simple Explanation)**

Imagine Kubernetes as a big office building with many rooms (resources like pods, services, secrets, deployments etc.). RBAC is like the security system that decides:
- **Who** can enter which rooms (authentication)
- **What** they can do in those rooms (authorization)
- Ex: Let's use a **Hospital Management System** as our analogy
    - **Authentication**: "Are you really Dr. Smith?" (verify identity)
    - **Authorization**: "Can Dr. Smith access ICU patient records?" (check permissions)

## **Key Components of RBAC**

### 1. **Subjects** (Who is asking?)
Think of subjects as people or systems trying to access the hospital:

**Users** (Real People)
```bash
# Example: A developer named "alice"
# In certificate: CN=alice, O=developers
```
- alice = username (CN = Common Name)
- developers = group (O = Organization)

**Groups** (Teams of People)
```bash
# Groups help manage multiple users easily
- doctors (can access patient records)
- nurses (can access basic patient info)  
- administrators (can access everything)
```
Users can have multiple Groups 

###  2. **Resources** (What are they trying to access?)
Resources are like different areas/things in the hospital:
```bash
# Common Kubernetes Resources (Hospital Analogy)
pods          # Patient rooms
services      # Hospital departments  
secrets       # Medicine cabinet (sensitive)
configmaps    # Hospital policies/procedures
deployments   # Staff scheduling
namespaces    # Hospital floors/wings
nodes         # Hospital buildings
```

### 3. **Verbs** (What do they want to do?)
Verbs are actions people can perform:
```bash
# Read Operations (Safe)
get     # "Can I see patient John's record?"
list    # "Can I see all patients in ICU?"
watch   # "Can I monitor patient status changes?"

# Write Operations (More Risky)
create  # "Can I add a new patient record?"
update  # "Can I modify patient treatment?"
patch   # "Can I update patient status?"

# Delete Operations (Most Risky)
delete  # "Can I remove patient record?"
```

### 4. **Roles** (Permissions given to Subjects)
- Roles are `namespace` scoped 
- Role defined in one `namespace` will not have any other `namespace`
```bash
# pod-reader Role (only works in dev namespace)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev    # Only in dev namespace
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]          # Access Pods
  verbs: ["get", "list"]       # Can view pods
```

### 5. **ClusterRole**
- Same as Roles but Permissions are given `Cluster wide`
- If any subject given permission with `ClusterRole`, can perform actions accros `namespace`
- Avoid using clusterRole until it is neccessary to use
```bash
# secret-reader Role (works throughout cluster)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]

```

### 6. **RoleBinding**
- Subject + Role = RoleBinding
- using RoleBinding we give role to subject and create a rolebinding
```bash
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-rb
  namespace: dev
subjects:
- kind: User    # subject
  name: bob     # name of user
roleRef:
  kind: Role
  name: pod-reader  # pod-reader role
```

### 7. **ClusterRoleBinding**
- Subject + ClusterRole = ClusterRoleBinding
- same as `Role` but applied for `ClusterRole`
```bash
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
- kind: User
  name: bob
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io

```

### To check the permissions of the bob user in dev namespaces:
```bash
kubectl auth can-i get pods --as=bob -n dev
```
### To check the permissions of the bob user:
```bash
kubectl auth can-i get secret --as=bob -n dev
```
---

## **How to Add User & Group in Self-Managed Cluster**

- When a Kubernetes cluster is created, it generates a Cluster **CA (Certificate Authority)**. To add a user, we create user credentials that will be used to authenticate the user.
    - `bob.key` (Private key)
    - `bob.crt` (Certificate)
- Generate private key for bob
    ```bash
    openssl genrsa -out bob.key 2048
    ```
- To create a Certificate we wil first create a **CSR(Certificate signing Request)**
    - CSR will contain **bob.key + CN(common name) + O(Group)**
    - Group are created from here and muiltiple groups can be given
    ```bash
    openssl req -new -key bob.key -out bob.csr -subj "/CN=bob/O=dev-team"
    ```
- Now we will create **Certificate** for bob
    - pass to path of ca.key and ca.crt
    ```bash
    openssl x509 -req -in bob.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out bob.crt -days 365
    ```
    - Note: Note: For different clusters, CA paths might be different:

    - Minikube: `~/.minikube/ca.crt and ~/.minikube/ca.key`
    - kubeadm: `/etc/kubernetes/pki/ca.crt and /etc/kubernetes/pki/ca.key`
- Now User has his **Private key(bob.key) and Certificate(bob.crt)**

- Add Bob as a user in **kubeconfig** with his credentials
    ```bash
    kubectl config set-credentials bob \
  --client-certificate=bob.crt \ # bob's certificate
  --client-key=bob.key           # bob's key
    ```
    - This adds a user named alice to your kubeconfig.
- Create a **Context** for Bob
    ```bash
    kubectl config set-context bob-context \    # name of context
  --cluster=minikube \  # name of your cluster
  --user=bob            # name of user
    ```
- Switch to Bob context
    ```bash
    kubectl config use-context bob-context
    ```
- View **kubeconfig file**
    ```bash
    kubectl config view
    ```

### Diagram that show User Authentication and Authorization is done
![Kubernetes RBAC Diagram](flow.png)