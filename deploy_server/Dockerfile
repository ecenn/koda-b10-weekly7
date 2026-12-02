# deploy server

FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install openssh-server -y

ARG pass

RUN useradd -ms /bin/bash new-user
RUN echo "new-user:${pass}" | chpasswd

RUN mkdir -m 0700 /home/new-user/.ssh
RUN chown new-user /home/new-user/.ssh

RUN mkdir -pm 0755 /run/sshd

CMD [ "/usr/sbin/sshd", "-D" ]
