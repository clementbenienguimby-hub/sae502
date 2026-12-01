FROM quay.io/frrouting/frr:10.1.0

RUN apk add --no-cache openssh python3 sudo \
 && ssh-keygen -A \
 && adduser -D -s /bin/sh ansible \
 && echo "ansible:*" | chpasswd -e \
 && addgroup ansible frrvty \
 && echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible \
 && chmod 440 /etc/sudoers.d/ansible \
 && sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons

COPY start.sh /usr/local/bin/start.sh
RUN chmod +x /usr/local/bin/start.sh

EXPOSE 22
CMD ["/usr/local/bin/start.sh"]
