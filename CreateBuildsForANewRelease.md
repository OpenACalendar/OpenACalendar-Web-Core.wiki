
    cd /tmp
    git clone https://github.com/OpenACalendar/OpenACalendar-Web-Core.git OpenACalendar
    cd OpenACalendar/
    git checkout v1.5.1
    rm Vagrantfile
    rm -r vagrant
    php composer.phar install
    yes | rm -R .git
    cd ..
    zip -r openacalendar-1.5.1.zip OpenACalendar/
