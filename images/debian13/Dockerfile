FROM debian:trixie-slim
SHELL ["/bin/bash", "-c"]
RUN apt-get update && apt-get install -y --no-install-recommends procps less nano vim-tiny psmisc file tree bc ncurses-base && \
    apt-get clean && rm -rf /var/lib/apt/lists/* /usr/share/doc/* /usr/share/locale/* /usr/share/man/* && \
    useradd -m -s /bin/bash student && \
    for f in /root/.bashrc /home/student/.bashrc; do \
      echo 'export TERM=xterm-256color' >> $f; \
      echo 'PS1="\[\e[1;32m\]\u@debian13\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\\$ "' >> $f; \
      echo "alias ls='ls --color=auto'" >> $f; done && \
    echo debian13 > /etc/hostname
WORKDIR /root
CMD ["/bin/bash","-l"]
