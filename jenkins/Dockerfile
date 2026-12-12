FROM jenkins/jenkins:lts

USER root

COPY rootCA.pem /usr/local/share/ca-certificates/mkcert-root.crt

RUN keytool -importcert -noprompt -trustcacerts \
    -alias mkcert-root \
    -file /usr/local/share/ca-certificates/mkcert-root.crt \
    -keystore "${JAVA_HOME}/lib/security/cacerts" \
    -storepass changeit

# Also trust it at the OS level (covers curl/wget inside the container, useful for debugging)
RUN update-ca-certificates

USER jenkins