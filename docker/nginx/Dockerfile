FROM ubuntu:22.04

# Install required packages (BEGINNER SAFE)
RUN apt update && apt install -y \
    build-essential \
    libpcre3-dev \
    zlib1g-dev \
    libssl-dev \
    wget \
    libpq-dev

WORKDIR /tmp

# Download OpenResty
RUN wget https://openresty.org/download/openresty-1.21.4.1.tar.gz

# Extract OpenResty
RUN tar -xzf openresty-1.21.4.1.tar.gz

# Build OpenResty with REQUIRED flags
RUN cd openresty-1.21.4.1 && \
    ./configure --prefix=/opt/openresty \
    --with-pcre-jit \
    --with-ipv6 \
    --without-http_redis2_module \
    --with-http_iconv_module \
    --with-http_postgres_module \
    -j8 && \
    make && make install

# Copy nginx configuration
COPY nginx.config /opt/openresty/nginx/conf/nginx.conf

EXPOSE 80

CMD ["/opt/openresty/nginx/sbin/nginx", "-g", "daemon off;"]

