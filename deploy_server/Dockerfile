# deploy server

FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install openssh-server -y

RUN useradd -ms /bin/bash jason

COPY id_rsa.pub /home/jason/.ssh/authorized_keys
RUN chmod 700 /home/jason/.ssh
RUN chmod 600 /home/jason/.ssh/authorized_keys

RUN chown -R jason:jason /home/jason/.ssh

RUN sed -i 's/^#PermitRootLogin .*/PermitRootLogin no/' /etc/ssh/sshd_config
RUN sed -i 's/^#PasswordAuthentication .*/PasswordAuthentication no/' /etc/ssh/sshd_config

RUN mkdir -pm 0755 /run/sshd

CMD [ "/usr/sbin/sshd", "-D" ]
