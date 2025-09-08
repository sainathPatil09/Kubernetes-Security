# Generate private key for Alice
openssl genrsa -out alice.key 2048

# Generate a CSR (Certificate Signing Request) for Alice
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=dev-team"

# Sign the CSR using Minikube’s CA
openssl x509 -req -in alice.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out alice.crt -days 365


<!-- add user in kubeconfig file -->
kubectl config set-credentials alice \
  --client-certificate=alice.crt \
  --client-key=alice.key

<!-- create context for user -->
kubectl config set-context alice-context \
  --cluster=minikube \
  --user=alice

<!-- switch context -->
kubectl config use-context alice-context

<!-- view all groups of user -->
openssl x509 -in alice.crt -text -noout | grep Subject:


<!-- TEST commands -->
kubectl auth can-i get pods --as=bob --as-group=prod -n prodenv
kubectl auth can-i delete pods --as=bob --as-group=prod -n prodenv
kubectl auth can-i get svc --as=bob --as-group=prod -n prodenv

<!-- With RBAC enabled (default), new users have zero access until you bind Roles.

The reason you can do everything is because your kubeconfig user is in the system:masters group (cluster-admin).

Without RBAC (very rare, insecure setup) → everyone can do everything. -->
