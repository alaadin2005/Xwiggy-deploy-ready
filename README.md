# Xwiggy: online food ordering

Angular 8, Spring Boot 2.1.6 (Java 8), MySQL. For learning only: passwords are stored in plain text and the APIs have no authorization.

## Docker Compose
    cp .env.example .env     # set strong passwords
    docker compose up -d --build
Open http://localhost:4200 (demo logins: user/user, merchant/merchant).

## Kubernetes
Needs a default StorageClass, an nginx ingress controller and, on bare metal, MetalLB.

    docker build -t alaadin2005/food-backend:1.0 ./xwiggy-back
    docker build -t alaadin2005/food-ui:1.0 ./xwiggy-app
    docker push alaadin2005/food-backend:1.0
    docker push alaadin2005/food-ui:1.0

    kubectl apply -f k8s/namespace.yaml
    kubectl -n food create secret generic db-secret \
      --from-literal=password='<password>' \
      --from-literal=root-password='<root-password>'
    kubectl apply -k .

Point food.local at the ingress IP in your hosts file.

`db/init.sql` runs only when the database volume is empty.
