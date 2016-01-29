```
RethinkDb.Driver.ReGrid
RethinkDb.Driver.Lobster
RethinkDb.Driver.Fuse
RethinkDb.Driver.FileStorage
```

Commands:
```
rg ls /foo
rg localhost ls

rg 192.168.0.4:2801 ls /
rg 192.168.0.4 ls /
rg 192.168.0.4 ls /file

rg 192.168.0.4 info /path/video.mp4

rg 192.168.0.4 -pool 5 put ./video.mp4 /video_uploads/video.mp4
rg 192.168.0.4 -pool 5 get /video_uploads/video.mp4 ./video.mp4

rg 192.168.0.4 fsck /
```