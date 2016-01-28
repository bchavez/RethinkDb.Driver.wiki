Commands:
```
lob ls /foo
lob localhost ls

lob 192.168.0.4:2801 ls /
lob 192.168.0.4 ls /
lob 192.168.0.4 ls /file

lob 192.168.0.4 -pool 5 put ./video.mp4 /video_uploads/video.mp4
lob 192.168.0.4 -pool 5 get /video_uploads/video.mp4 ./video.mp4

lob 192.168.0.4 fsck /
lob 192.168.0.4 fsck -stale 25d /some/path
```