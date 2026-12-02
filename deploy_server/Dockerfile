# deploy server

FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install openssh-server -y

ARG pass

RUN useradd -ms /bin/bash jason
RUN echo "jason:${pass}" | chpasswd

RUN mkdir -m 0700 /home/jason/.ssh
RUN chown jason /home/jason/.ssh

RUN mkdir -pm 0755 /run/sshd

CMD [ "/usr/sbin/sshd", "-D" ]
