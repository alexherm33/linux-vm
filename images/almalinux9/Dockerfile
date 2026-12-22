FROM almalinux:9.7
# dnf blijft aanwezig (geen internet in de browser, maar rpm -qa, dnf history, dnf list installed werken wel)
RUN dnf install -y --setopt=install_weak_deps=False procps-ng less nano vim-minimal psmisc file tree bc findutils tar gzip which shadow-utils util-linux hostname ncurses-base && \
    dnf clean all && rm -rf /usr/share/doc/* /usr/share/locale/* /usr/share/man/* /var/cache/dnf/* && \
    useradd -m -s /bin/bash student && \
    for f in /root/.bashrc /home/student/.bashrc; do \
      echo 'export TERM=xterm-256color' >> $f; \
      echo 'PS1="[\u@almalinux9 \W]\\$ "' >> $f; \
      echo "alias ls='ls --color=auto'" >> $f; done && \
    echo almalinux9 > /etc/hostname
WORKDIR /root
CMD ["/bin/bash","-l"]
