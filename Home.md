
***
Welcome to the laravel_php_webApp wiki!

# Sprint_Meeting_4 15/9/2025
## User story 7:
### Database model
1. Khái niệm

Model là đại diện cho bảng trong cơ sở dữ liệu và các bản ghi của bảng đó.

Laravel sử dụng Eloquent ORM để thao tác dữ liệu theo hướng Object-Oriented, không cần viết SQL thủ công.

Quy tắc đặt tên: Model dùng số ít, bảng database dùng số nhiều.

Ví dụ: Model Product → bảng products.

2. Các chức năng chính

2.1 Tạo dữ liệu (Create)

Method |	Mô tả

create()	| Tạo bản ghi mới và lưu vào database.

firstOrCreate() |	Tìm bản ghi theo điều kiện; nếu không tồn tại thì tạo mới.

updateOrCreate() |	Nếu bản ghi tồn tại thì update, nếu không tạo mới.

2.2 Đọc dữ liệu (Read)

Method |	Mô tả

all() |	Lấy tất cả bản ghi.

find($id) / findOrFail($id) |	Lấy bản ghi theo ID.

where() / first() |	Lọc dữ liệu theo điều kiện.

pluck() |	Lấy một cột dữ liệu.

2.3 Cập nhật dữ liệu (Update)

Method |	Mô tả

$model->save() |	Cập nhật bản ghi sau khi chỉnh sửa thuộc tính.

update() |	Cập nhật trực tiếp từ query.

increment() / decrement() |	Tăng hoặc giảm giá trị số.

2.4 Xóa dữ liệu (Delete)

Method |	Mô tả

$model->delete() |	Xóa bản ghi.

destroy($id) |	Xóa theo ID.

truncate() |	Xóa tất cả bản ghi trong bảng.

2.5 Quan hệ giữa các Model (Relationships)

Loại quan hệ |	Mục đích

hasOne |	Một bản ghi liên kết với một bản ghi khác.

hasMany |	Một bản ghi liên kết với nhiều bản ghi khác.

belongsTo |	Ngược lại của hasOne/hasMany.

belongsToMany |	Quan hệ nhiều-nhiều với bảng trung gian.

### Code
php artisan make:model Inventory
### Nhận xét
<img width="649" height="803" alt="Screenshot (1339)" src="https://github.com/user-attachments/assets/defc93b5-e297-415f-81f7-96973cf8aaa7" />

## User story 8:
### Migration
Migration trong Laravel là một hệ thống quản lý phiên bản cơ sở dữ liệu (database version control). Thay vì phải tự chỉnh sửa thủ công cấu trúc cơ sở dữ liệu trên từng máy tính của thành viên trong nhóm, migration cho phép bạn định nghĩa các thay đổi về cấu trúc cơ sở dữ liệu bằng code PHP. Điều này giúp đồng bộ hóa cấu trúc cơ sở dữ liệu trong quá trình phát triển dự án và triển khai (deployment).

Các thành phần chính của Migration
File Migration: Mỗi migration là một file PHP riêng biệt, được tạo ra bằng lệnh php artisan make:migration. Tên file thường bao gồm một timestamp và tên migration, ví dụ: 2025_09_15_084214_create_users_table.php.

Method up(): Phương thức này chứa logic để tạo ra hoặc sửa đổi cấu trúc bảng cơ sở dữ liệu. Nó được chạy khi bạn thực thi lệnh php artisan migrate. Ví dụ: tạo một bảng mới, thêm một cột mới, hoặc thay đổi kiểu dữ liệu của một cột.

Method down(): Phương thức này chứa logic để hoàn tác (revert) các thay đổi đã thực hiện trong phương thức up(). Nó được chạy khi bạn sử dụng lệnh php artisan migrate:rollback. Ví dụ: xóa một bảng, hoặc xóa một cột.

Tại sao lại sử dụng Migration?
Kiểm soát phiên bản: Migration giúp bạn theo dõi lịch sử thay đổi của cơ sở dữ liệu giống như cách bạn theo dõi code bằng Git. .

Đồng bộ hóa nhóm: Tất cả các thành viên trong nhóm phát triển đều có thể chạy các migration để có cùng một cấu trúc cơ sở dữ liệu, loại bỏ sự khác biệt giữa các môi trường phát triển.

Triển khai dễ dàng: Khi triển khai ứng dụng lên server, bạn chỉ cần chạy lệnh php artisan migrate để cập nhật cơ sở dữ liệu, thay vì phải thực hiện các thao tác thủ công phức tạp.

Bảo trì hiệu quả: Dễ dàng hoàn tác các thay đổi nếu có lỗi xảy ra bằng cách sử dụng migrate:rollback.
### Code
php artisan make:migration create_inventory_table
### Nhận xét
<img width="799" height="767" alt="Screenshot (1340)" src="https://github.com/user-attachments/assets/4cbdad68-8d86-4e42-be3e-27d52b435cee" />

## User story 9:
### ORM
ORM là viết tắt của Object-Relational Mapping, một kỹ thuật lập trình cho phép bạn tương tác với cơ sở dữ liệu bằng cách sử dụng các đối tượng (objects) và phương thức của ngôn ngữ lập trình, thay vì phải viết các câu lệnh SQL truyền thống.

Cách hoạt động của ORM
Về cơ bản, ORM tạo ra một lớp (layer) trừu tượng giữa ứng dụng của bạn và cơ sở dữ liệu. Nó ánh xạ các bảng trong cơ sở dữ liệu thành các lớp (classes) và các hàng (rows) thành các đối tượng (objects).

Bảng → Lớp (Class/Model): Ví dụ, bảng users trong cơ sở dữ liệu sẽ được ánh xạ thành một lớp User.

Cột → Thuộc tính (Property): Các cột như name, email sẽ trở thành các thuộc tính của lớp User.

Hàng → Đối tượng (Object): Mỗi hàng trong bảng users sẽ trở thành một đối tượng cụ thể của lớp User.

Thay vì viết câu lệnh SQL như SELECT * FROM users WHERE id = 1, bạn sẽ sử dụng cú pháp của ORM, ví dụ như User::find(1) trong Laravel Eloquent, để thực hiện cùng một thao tác.

Ưu điểm của ORM
Tăng tốc độ phát triển: Lập trình viên không cần phải viết SQL thủ công, giúp giảm thời gian và công sức.

Dễ bảo trì: Mã nguồn sử dụng ORM dễ đọc, dễ hiểu và dễ bảo trì hơn so với việc nhúng các câu lệnh SQL vào code.

Độc lập với hệ quản trị CSDL: Hầu hết các ORM đều hỗ trợ nhiều loại cơ sở dữ liệu (MySQL, PostgreSQL, SQL Server). Bạn có thể dễ dàng chuyển đổi CSDL mà không cần thay đổi code.

Giảm thiểu lỗi bảo mật: ORM thường tích hợp sẵn các biện pháp chống lại SQL Injection, một trong những lỗ hổng bảo mật phổ biến nhất.

Nhược điểm của ORM
Hiệu suất: Trong một số trường hợp phức tạp, ORM có thể tạo ra các câu lệnh SQL không tối ưu, gây ảnh hưởng đến hiệu suất.

Học tập: Để sử dụng ORM hiệu quả, lập trình viên cần phải học cách sử dụng các phương thức và cú pháp của nó, đôi khi phức tạp hơn so với việc viết SQL đơn giản.

Kiểm soát: ORM có thể làm mất đi một phần sự kiểm soát chi tiết của lập trình viên đối với các truy vấn cơ sở dữ liệu.
### Code
php artisan key:generate

php artisan migrate

php artisan db:seed

### Nhận xét
PS E:\laravel-php\inventoryManagement> php artisan key:generate

   INFO  Application key set successfully.

PS E:\laravel-php\inventoryManagement> php artisan migrate

   INFO  Running migrations.

  2025_09_15_010735_create_inventory_table ............................................................................................. 5.26ms DONE
  2025_09_15_014009_create_product_table ............................................................................................... 4.08ms DONE
  2025_09_15_014021_create_supplier_table .............................................................................................. 2.67ms DONE

php artisan db:seed

   INFO  Seeding database.

# Sprint_Meeting_5 22/9/2025
## User Story 10:
### Authentication
Authentication (Xác thực) trong Laravel là quá trình xác minh danh tính của người dùng, thường thông qua việc kiểm tra tên người dùng/email và mật khẩu. Laravel cung cấp nhiều công cụ mạnh mẽ và dễ sử dụng để xây dựng hệ thống xác thực, từ các gói tự động đến các lớp bảo mật tùy chỉnh.

### Nhận xét
Chưa thể hoàn thiện
## User Story 11:
### CRUD
1. Khái niệm

CRUD là từ viết tắt của Create, Read, Update, và Delete—bốn chức năng cơ bản và thiết yếu nhất trong mọi ứng dụng tương tác với cơ sở dữ liệu. Trong Laravel, các thao tác CRUD được thực hiện dễ dàng và hiệu quả thông qua Eloquent ORM (Object-Relational Mapping).

2. Code



# Sprint_Meeting_6 29/9/2025
## User Story 12:
### Connect Cloud Database
1. Cloud Database
Cloud Database trong Laravel thực chất là việc sử dụng các dịch vụ cơ sở dữ liệu được quản lý và lưu trữ trên nền tảng đám mây (Cloud Providers) thay vì một máy chủ vật lý hoặc máy chủ ảo tự quản lý. Laravel không có một loại "Cloud Database" riêng biệt, mà nó hỗ trợ kết nối và làm việc với bất kỳ cơ sở dữ liệu đám mây nào tương thích.

2. Kết nối project
<img width="1141" height="305" alt="Screenshot (1370)" src="https://github.com/user-attachments/assets/802c1394-05aa-467f-ae88-a0c195f418c8" />
<img width="945" height="227" alt="Screenshot (1371)" src="https://github.com/user-attachments/assets/76372da0-d0b7-4ee3-9214-d4d14ff8c51e" />
<img width="1116" height="471" alt="Screenshot (1372)" src="https://github.com/user-attachments/assets/d323d166-7cda-4500-81b0-5b749e2883ae" />

# Sprint_Meeting_7 11/10/2025
## User Story 13: 
### Restful API Request get
1. Miêu tả

GET là phương thức HTTP được sử dụng để truy vấn và đọc dữ liệu từ một tài nguyên (resource) cụ thể trên máy chủ. Đặc điểm nổi bật nhất của GET là tính an toàn (Safe) và bất biến (Idempotent): nó không được phép thay đổi trạng thái của tài nguyên trên server, và gửi nhiều yêu cầu liên tiếp sẽ trả về cùng một kết quả. Dữ liệu bổ sung (như điều kiện lọc hoặc phân trang) được truyền qua chuỗi truy vấn (query string) trong URL, và kết quả trả về thường là dữ liệu JSON kèm theo mã trạng thái 200 OK.

2. Code 

php artisan make:controller TestAPIController --api

<img width="1463" height="453" alt="Screenshot (1503)" src="https://github.com/user-attachments/assets/ca52bd91-9716-4cfe-8f2f-3b21ef296bd6" />
<img width="1484" height="597" alt="Screenshot (1504)" src="https://github.com/user-attachments/assets/8f6f89d5-8ee8-4c5d-b889-3accbf46cae0" />

3. Demo
<img width="1865" height="158" alt="Screenshot (1502)" src="https://github.com/user-attachments/assets/5cb18b7c-d72a-4ebb-a308-4bc56dd716f5" />

## User Story 14:
### Restful API Request Post
1. Miêu tả

Phương thức POST được sử dụng để tạo mới một tài nguyên hoặc gửi dữ liệu để xử lý trên máy chủ. Đặc điểm quan trọng là nó không an toàn (thay đổi trạng thái server) và không bất biến (non-idempotent), nghĩa là mỗi yêu cầu POST lặp lại sẽ tạo ra một bản ghi mới. Dữ liệu cần tạo được truyền trong phần thân (request body) của yêu cầu, thường ở định dạng JSON. Sau khi thành công, server thường trả về mã trạng thái 201 Created và đường dẫn (Location header) tới tài nguyên vừa tạo.

2. Code

3. Demo

<img width="1388" height="490" alt="Screenshot (1518)" src="https://github.com/user-attachments/assets/56dcba42-f8f0-4705-9378-047b032a4423" />


