FROM ubuntu:24.04

WORKDIR /app
COPY . .
RUN apt-get update && apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs
RUN npm install
RUN npm install -g serve
RUN npm run build

EXPOSE 5001
CMD ["serve", "-s", "-l", "5001", "build"]