## Workflow

1. Toàn bộ member fork repo từ https://github.com/dogiadat/auto_changelog_example và chỉ làm việc trên repo cá nhân vừa fork

2. Leader tạo ticket và họp bàn với team để assign cho member
    - Issue là feature sẽ không gán label
    - Issue là bug sẽ gán thêm label `bug`
3. Dev được assign issue thực hiện các công việc:
    - Chuẩn bị làm 1 issue nào đó, add label `to do` cho issue đó (hoặc kéo issue trong waffle từ cột `New` sang cột `To Do`)
    - Tạo branch mới với issue được assign tương ứng, Cách đặt tên branch:

              -  feature/{issue_id}-ten-nhanh // đối với issue là tính năng

              -  fix/{issue_id}-ten-nhanh // khi issue là bug
   (khi đó issue sẽ tự động được add label `in progress`/ tự động chuyển sang cột `In Progress` trong waffle)

    - Sau đó tiến hành viết code trên branch mới.
4. Pull Request
    - Khi dev xong tạo pullrequest tới nhánh master của repo chính và gửi cho leader và các dev khác review
    - Trong description của pull thêm `close #issue_id` => khi pull merged thì issue tự động close và chuyển sang cột `Done` trong waffle
    - Những issue nào chưa muốn review thì thêm [WIP] vào trước tên pull request
    - Trong quá trình review, có comment => fix hoặc trả lời hết comment
    - Dev và leader review ok thì sẽ approve, chỉ leader mới có quyền merged