Most of these scripts interact directly with the mysql database, so they need a `~/.my.cnf` file configured to allow RW access to the `mythconverg.*` tables.

I have no idea how useful these scripts would be to other people, but they can be very useful if, like me, you have lots of disk space and rarely delete anything so have a few thousand recordings. The myth interface doesn't really scale well to that many recordings.

I have a few other ideas for other myth utils too, lurking on my TODO list. Highest priority is a command line tool (or tools) to list upcoming shows, schedule a recording, list upcoming recordings, and cancelling scheduled recordings.

I'd also like to write a GUI tool to manage recordings and job queues etc. all of the functionality above but in a GUI. search for and select/tag recordings and then run some operation (transcode, delete, rebuild index, whatever) on all selected items. ditto for the job queue. unfortunately, I can't see myself getting the time to do this any time soon.

An old version of this page, with a few more really crappy scripts can be found at http://taz.net.au/mythtv-tools/

---

**myth-list-new.sh**:

This started off being a simple tool to list "new" (i.e. untranscoded) recordings. now does a lot more.

    Usage: myth-list-new.sh [OPTIONS] [title search string]
    
    OPTIONS:
      -l, --like          mysql 'LIKE' search rather than equals
      -r, --regexp        mysql 'REGEXP' search rather than equals
    
      -c, --cutlist      cutlist 0 or 1 (Default: either)
      -t, --totals-only  only display totals
    
      -T, --transcoded   transcoded 0=no, 1=yes, 2=either (Default: 1)
      -b, --bookmark     bookmark 0 or 1 (Default: either)
      -w, --watched      watched 0 or 1 (Default: either)
      -f, --flagged      commflagged 0 or 1 (Default: either)
      -o, --hostname     show recording host
      -n, --filename     show recording filename
    
      -q, --queue        output SQL to insert transcode commands into jobqueue table
      -e, --execute      execute SQL rather than display it
      --force            force queuing of finished jobs that are still listed in the queue
    
      -d, --debug        show SQL commands as they are run
      -h, --help         this usage message
    
      -7, --seven        exclude ABC News and 7.30 Report
    
      -s, --sort         sort by title, size, date (Default: date)
      -L, --limit        SQL query limit (Default: no limit)
      -A, --ASC          sort ASCENDING (Default for title)
      -D, --DESC         sort DESCENDING (Default for size, date)

The `--force` option is useful because, by default, the script won't requeue a job if it's still in the queue (even if with status = 272 for completed or status = 304 for errored). sometimes it's convenient to force a requeue in that situation, rather than wait for the old queue entry to expire in a day or so.

The `-7` option is probably completely useless to anyone but me. Unless you also record the (Australian) ABC News & 7.30 Report shows but don't bother transcoding them because you only keep a week's worth of episodes. Which seems a bit unlikely. Think of it as an example of how to modify the script to exclude stuff you're not interested in seeing :)

This script is pretty much complete and finished. The only thing i can think of that needs to be added to it is the ability to specify which transcoder to use, which would require updating the transcoder setting in the recorded table. It's low priority on my TODO list.

---

**myth-list-queue.sh**:

List entries in the myth job queue.

    Usage: myth-list-queue.sh [OPTIONS]
    
    OPTIONS:
      -r, --running      show running jobs
      -q, --queued       show queued jobs
      -c, --completed    show completed jobs
      -e, --errors       show errored jobs
      -f, --flag         show commflag jobs
      -t, --transcoded   show transcode jobs
      -h, --help         this usage message
    
      -s, --sort         sort by title, chanid, starttime, inserttime (default), host
      -A, --ASC          sort ASCENDING (default)
      -D, --DESC         sort DESCENDING

The default is to show all items in the queue - running, queued, completed, & errored.

One Of These Days<tm> I'll add the ability to delete an entry from the queue. And requeue as well (i.e. clear the `hostname` field so that some other machine running `mythbackend` or `mythjobqueue` can grab the job).

It wouldn't be difficult to do that, but I haven't needed those features myself yet, so I haven't done it.

---

**myth-list-titles.sh**:

Search for titles in the recording database.

    Usage: myth-list-titles.sh [OPTIONS] [title search string]
    
    OPTIONS:
      -l, --like          mysql 'LIKE' search rather than equals
      -r, --regexp        mysql 'REGEXP' search rather than equals
      -w, --watched       watched 0 or 1 (default = either)
      -t, --totals-only   only display totals
      -b, --basename-only only display basename of recording
    
      -s, --sort         sort by title, size, date (default)
      -A, --ASC          sort ASCENDING (DEFAULT)
      -D, --DESC         sort DESCENDING
    
      -d, --debug         debug mode
      -h, --help          this usage message

Also One Of These Days<tm>, I'll add the ability to insert transcode and commflag jobs into the job queue, as well as deleting recordings and rebuilding indexes.

The script really needs more ability to filter search results (e.g. to select specific episodes or all *except* for specific episodes, or the most recent N episodes, search by subtitle as well as title, etc) before i can do that. At which point, it should be renamed myth-search or something like that.

It may be a good idea to merge this script and `myth-list-new.sh` into one script that does it all. OTOH, while they're similar in function they each have a quite different focus (titles vs attributes) which would probably make the command line options clumsy if i combined them.  I still haven't decided.


---

**myth-list-transcoders.sh**:

Does exactly what the name says.  Doesn't have any useful options.

    Usage: myth-list-transcoders.sh
    
    OPTIONS:
      -h, --help          this usage message
    
    