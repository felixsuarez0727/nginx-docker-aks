# AKS Hello World

This guide walks you through deploying a simple static application using NGINX and Docker in an Azure Kubernetes Service (AKS) cluster.


## Steps
1. **Create index.html**

    ```html
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Hello World from AKS</title>
        <script src="https://cdn.tailwindcss.com"></script>
    </head>
    <body
        class="bg-gradient-to-br from-blue-900 to-indigo-800 min-h-screen flex items-center justify-center"
    >
        <div
        class="bg-white p-10 rounded-2xl shadow-2xl text-center max-w-md w-full"
        >
        <h1 class="text-4xl font-bold text-gray-800 mb-4">👋 Hello World</h1>
        <p class="text-gray-600 text-lg">
            Deployed on <span class="font-semibold text-indigo-600">Azure AKS</span>
        </p>
        <div class="mt-6">
            <span
            class="inline-block bg-indigo-100 text-indigo-700 text-sm px-4 py-1 rounded-full font-medium"
            >
            🚀 Ready to scale
            </span>
        </div>
        </div>
    </body>
    </html>
    ```

2. **Create a Dockerfile**

    ```bash
    FROM nginx:alpine
    COPY index.html /usr/share/nginx/html/index.html
    ```

3. **Create a deployment.yaml**

    ```YAML
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: hello-aks
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: hello-aks
    template:
        metadata:
        labels:
            app: hello-aks
        spec:
        containers:
        - name: hello-aks
            image: felixdavidazure/hello-demo-image
            ports:
            - containerPort: 80

    ```

4. **Create a service.yaml**

    ```YAML
    apiVersion: v1
    kind: Service
    metadata:
    name: hello-aks-service
    spec:
    type: LoadBalancer
    selector:
        app: hello-aks
    ports:
    - protocol: TCP
        port: 80
        targetPort: 80
    ```

5. **Build and run docker locally**

    
    Build
    ```bash
    docker build -t hello-demo-image .
    ```
    
    Run the image exposing port 8080
    ```bash
    docker run -d -p 8080:80 --name hello-demo hello-demo-image
    ```

    Visit [localhost:8080](localhost:8080) in your browser to test it.  

6. **Push to dockerhub**

    Tag the image so it can be pushed.

    ```bash
    docker build -t felixdavidazure/hello-demo-image .
    ```

    Push the image
    ```bash
    docker push felixdavidazure/hello-demo-image
    ```

    In your browser go to [https://hub.docker.com/](https://hub.docker.com/) to test it


7. **Register azure provider (One time setup)**

    Register.
    ```bash
    az provider register --namespace Microsoft.OperationalInsights
    az provider register --namespace Microsoft.ContainerService
    az provider register --namespace Microsoft.Insights
    ```

    Verify

    ```bash
    az provider show --namespace Microsoft.OperationalInsights --query "registrationState"
    az provider show --namespace Microsoft.ContainerService --query "registrationState"
    az provider show --namespace Microsoft.Insights --query "registrationState"
    ```

8. **Create Resource Group**
    ```bash
    az group create --name demo-aks-rg --location eastus
    ```

9. **Create AKS Cluster**

    ```bash
    az aks create `
    --resource-group demo-aks-rg `
    --name demo-aks-cluster `
    --node-count 1 `
    --node-vm-size Standard_B2s `
    --generate-ssh-keys
    ```


10. **Connect to cluster**

    ```bash
    az aks get-credentials --resource-group demo-aks-rg --name demo-aks-cluster
    ```

11. **Verify active cluster**

    ```
    kubectl get nodes
    ```


12. **Deploy resources**

    ```bash
    kubectl apply -f deployment.yaml
    kubectl apply -f service.yaml
    ```

13. **Retrieve public IP**

    ```bash
    kubectl get service hello-aks-service
    ```

    Copy External IP
    ```bash
    NAME                TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)        AGE
    hello-aks-service   LoadBalancer   10.0.70.63   51.8.221.133   80:31787/TCP   11h
    ```

    Visit the EXTERNAL-IP (e.g. [http://51.8.221.133](http://51.8.221.133)) to test the deployed app.

14. **Delete AKS**

    ```bash
    az aks delete `
    --resource-group demo-aks-rg `
    --name demo-aks-cluster `
    --yes `
    --no-wait
    ```

15. **Delete Resource Group**

    ```bash
    az group delete `
    --name demo-aks-rg `
    --yes `
    --no-wait
    ```