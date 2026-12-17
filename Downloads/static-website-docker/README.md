# Static Website with Docker

This starter project packages a simple static website in an Nginx Docker image.

## 1. Build the Docker image

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/static-website:1.0 .
```

## 2. Test it locally

```bash
docker run -d --name static-site -p 8080:80 YOUR_DOCKERHUB_USERNAME/static-website:1.0
```

Open http://localhost:8080 in your browser.

To stop and remove the container:

```bash
docker stop static-site
docker rm static-site
```

## 3. Sign in to Docker Hub

```bash
docker login
```

Enter your Docker Hub username and password/access token when prompted.

## 4. Push the image to Docker Hub

```bash
docker push YOUR_DOCKERHUB_USERNAME/static-website:1.0
```

The image will appear in your Docker Hub repositories.

## 5. Run the image from Docker Hub

```bash
docker run -d --name static-site -p 8080:80 YOUR_DOCKERHUB_USERNAME/static-website:1.0
```

## Customize the website

Edit `index.html`, then rebuild the image and push it again. Use a new tag such as `1.1` if you want to keep the previous version.

**Note:** Docker Hub stores and distributes Docker images; it does not directly host a ZIP file as a live website. This ZIP contains the website source and Dockerfile needed to build and publish the image. A machine or hosting platform must run the container to make the site publicly accessible.
