|Các hàm / Function| Tham số | Ví Dụ | Mô Tả|
|--|--|--|--|
| getSongDetail() | $key: key của bài hát được lấy trên Url | getSongDetail($key) | Lấy Thông Tin Bài Hát
| getVideoDetail() | $key: key của video được lấy trên Url | getVideoDetail($key) | Lấy thông tin video
| getPlaylistDetail() | $key: key của video được lấy trên Url | getPlaylistDetail($key) | Lấy thông tin playlist
| getSongSearch() | $keyword:Từ tìm kiếm ; $page: trang tìm kiếm, $size: số item trên 1 trang | getSongSearch($keyword,1,5) | Tìm kiếm bài hát trên nhaccuatui
| getVideoSearch() | $keyword:Từ tìm kiếm ; $page: trang tìm kiếm, $size: số item trên 1 trang | getVideoSearch($keyword,1,5) | Tìm kiếm bài hát trên nhaccuatui
| getPlaylistSearch() | $keyword:Từ tìm kiếm ; $page: trang tìm kiếm, $size: số item trên 1 trang | getPlaylistSearch($keyword,1,5) | Tìm kiếm bài hát trên nhaccuatui
| getLyric() | $key: key của video được lấy trên Url | getLyric($key) | Lấy lời bài hát của bài hát 
| getListSongGenre() | null | getListSongGenre() | Lấy danh sách thể loại bài hát
| getListVideoGenre() | null | getListVideoGenre() | Lấy danh sách thể loại video
| getListPlaylistGenre() | null | getListPlaylistGenre() | Lấy danh sách thể loại playlist
| getSongByGenre() | $id: id thể loại | getSongByGenre($id) | Lấy danh sách bài hát theo thể loại
| getVideoByGenre() | $id: id thể loại | getVideoByGenre($id) | Lấy danh sách bài hát theo thể loại
| getPlaylistByGenre() | $id: id thể loại | getPlaylistByGenre($id) | Lấy danh sách bài hát theo thể loại
| getListTopic()| null | getListTopic() | Lấy danh sách chủ đề (cho playlist)
| getPlaylistByTopic() | $id: id của chủ đề | getPlaylistByTopic($id) | Lấy playlist theo chủ đề
| getVnSongChart() | null | getVnSongChart() | Lấy top 20 bảng xếp hạng bài hát VN
| getUSUKSongChart() | null | getUSUKSongChart() | Lấy top 20 bảng xếp hạng bài hát Âu Mỹ
| getKoSongChart() | null | getKoSongChart() | Lấy top 20 bảng xếp hạng bài hát Hàn Quốc
| getVnVideoChart() | null | getVnVideoChart() | Lấy top 20 bảng xếp hạng MV VN
| getUSUKVideoChart() | null | getVnVideoChart() | Lấy top 20 bảng xếp hạng MV Âu Mỹ
| getKoVideoChart() | null | getVnVideoChart() | Lấy top 20 bảng xếp hạng MV Hàn Quốc