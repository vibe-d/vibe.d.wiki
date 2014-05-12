This is linux only. Create a file called run.sh with the following content

    #!/bin/bash
    
    NAME=`sed -ne 's/.*"name": "\(.*\)".*/\1/; T; p' dub.json`
    
    while true ;
    do
        dub build
        if [ "$?" == "0" ] ; then
            dub &
        fi
        inotifywait -r --exclude='.*\.css' --exclude '^.*#.*' --exclude dub.json --exclude $NAME -e modify ./
        killall $NAME
    done

Now make it executable using _chmod a+x run.sh_. You may need to install inotify-tools e.g. _apt-get install inotify-tools_.

Simply goto the project root directory and call ./run.sh
It will start vibe and then listen for changes in the project which will trigger a rebuild/restart.




