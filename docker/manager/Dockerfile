FROM python:3.12-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends openssh-client \
 && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir "ansible==11.*"

RUN useradd -m -u 1000 -s /bin/bash ansible
USER ansible
WORKDIR /ansible

CMD ["sleep", "infinity"]
