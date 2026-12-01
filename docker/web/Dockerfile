FROM nginx:1.27-alpine

RUN apk add --no-cache openssh python3 sudo \
 && ssh-keygen -A \
 && adduser -D -s /bin/sh ansible \
 && echo "ansible:*" | chpasswd -e \
 && echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible \
 && chmod 440 /etc/sudoers.d/ansible

COPY start.sh /usr/local/bin/start.sh
RUN chmod +x /usr/local/bin/start.sh

EXPOSE 22 443
CMD ["/usr/local/bin/start.sh"]
