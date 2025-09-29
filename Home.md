Welcome to the laravel_php_webApp wiki!
# Sprint_Meeting_4
## User story 7:
### Database model
1. Khái niệm

Model là đại diện cho bảng trong cơ sở dữ liệu và các bản ghi của bảng đó.

Laravel sử dụng Eloquent ORM để thao tác dữ liệu theo hướng Object-Oriented, không cần viết SQL thủ công.

Quy tắc đặt tên: Model dùng số ít, bảng database dùng số nhiều.

Ví dụ: Model Product → bảng products.
2. Các chức năng chính
2.1 Tạo dữ liệu (Create)
Method	Mô tả
create()	Tạo bản ghi mới và lưu vào database.
firstOrCreate()	Tìm bản ghi theo điều kiện; nếu không tồn tại thì tạo mới.
updateOrCreate()	Nếu bản ghi tồn tại thì update, nếu không tạo mới.
2.2 Đọc dữ liệu (Read)
Method	Mô tả
all()	Lấy tất cả bản ghi.
find($id) / findOrFail($id)	Lấy bản ghi theo ID.
where() / first()	Lọc dữ liệu theo điều kiện.
pluck()	Lấy một cột dữ liệu.
2.3 Cập nhật dữ liệu (Update)
Method	Mô tả
$model->save()	Cập nhật bản ghi sau khi chỉnh sửa thuộc tính.
update()	Cập nhật trực tiếp từ query.
increment() / decrement()	Tăng hoặc giảm giá trị số.
2.4 Xóa dữ liệu (Delete)
Method	Mô tả
$model->delete()	Xóa bản ghi.
destroy($id)	Xóa theo ID.
truncate()	Xóa tất cả bản ghi trong bảng.
2.5 Quan hệ giữa các Model (Relationships)
Loại quan hệ	Mục đích
hasOne	Một bản ghi liên kết với một bản ghi khác.
hasMany	Một bản ghi liên kết với nhiều bản ghi khác.
belongsTo	Ngược lại của hasOne/hasMany.
belongsToMany	Quan hệ nhiều-nhiều với bảng trung gian.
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

# Sprint Meeting 5
## User Story 10:
### Authentication

# Sprint Meeting 6
## User Story 12:
### Connect Cloud Database
1. Cloud Database
<html>
<body>
<!--StartFragment--><p>Cloud Database trong Laravel thực chất là việc <b>sử dụng các dịch vụ cơ sở dữ liệu được quản lý và lưu trữ trên nền tảng đám mây</b> (Cloud Providers) thay vì một máy chủ vật lý hoặc máy chủ ảo tự quản lý. Laravel không có một loại "Cloud Database" riêng biệt, mà nó <b>hỗ trợ kết nối và làm việc với bất kỳ cơ sở dữ liệu đám mây nào</b> tương thích.</p><p>Dưới đây là cách Laravel tương tác và sử dụng các dịch vụ cơ sở dữ liệu đám mây chính.</p><p></p><h2>1. Các Dịch Vụ Cơ Sở Dữ Liệu Đám Mây Phổ Biến</h2><p></p><p>Laravel có thể dễ dàng kết nối với các dịch vụ DB được quản lý (Managed Database Services) từ các nhà cung cấp lớn:</p><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Nhà Cung Cấp Đám Mây | Dịch Vụ CSDL Phổ Biến | Loại Cơ Sở Dữ Liệu Tương Thích
-- | -- | --
Amazon Web Services (AWS) | Amazon RDS (Relational Database Service) | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server
Google Cloud Platform (GCP) | Cloud SQL | MySQL, PostgreSQL, SQL Server
Microsoft Azure | Azure Database | MySQL, PostgreSQL, SQL Server
DigitalOcean | Managed Databases | MySQL, PostgreSQL

</div><div _ngcontent-ng-c3751357119="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"><button _ngcontent-ng-c3751357119="" mat-button="" class="mdc-button mat-mdc-button-base export-sheets-button-container mat-mdc-button mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" jslog="184701;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_f337465c2f1e132a&quot;,&quot;c_374d8a05bf4a458b&quot;,null,null,null,null,null,null,1,null,null,null,0]]"><span class="mat-mdc-button-persistent-ripple mdc-button__ripple"></span><span class="mdc-button__label"><span _ngcontent-ng-c3751357119="" class="export-sheets-button"><span _ngcontent-ng-c3751357119="" class="export-sheets-icon"><mat-icon _ngcontent-ng-c3751357119="" role="img" fonticon="drive_spreadsheet" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="drive_spreadsheet"></mat-icon></span><span _ngcontent-ng-c3751357119="">Xuất sang Trang tính</span></span></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----></table-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></div></div><p></p><h2>2. Cách Laravel Kết Nối và Làm Việc</h2><p></p><p>Việc cấu hình Cloud Database trong Laravel rất đơn giản và chủ yếu nằm trong file cấu hình môi trường <b><code>.env</code></b>. Laravel <b>Eloquent ORM</b> và <b>Query Builder</b> được thiết kế để hoạt động độc lập với loại cơ sở dữ liệu, miễn là driver PHP tương ứng đã được cài đặt.</p><p></p><h3>Cấu hình trong <code>.env</code></h3><p></p><p>Bạn chỉ cần thay đổi các thông số kết nối từ cơ sở dữ liệu cục bộ sang thông tin của cơ sở dữ liệu đám mây:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c3781268662="" class="ng-tns-c3781268662-44 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c3781268662="" class="code-block ng-tns-c3781268662-44 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_f337465c2f1e132a&quot;,&quot;c_374d8a05bf4a458b&quot;,null,&quot;rc_b42400a07165bfdd&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahcKEwjn-L_f7vyPAxUAAAAAHQAAAAAQSA" style="display: block;"><!----><div _ngcontent-ng-c3781268662="" class="formatted-code-block-internal-container ng-tns-c3781268662-44"><div _ngcontent-ng-c3781268662="" class="animated-opacity ng-tns-c3781268662-44"><pre _ngcontent-ng-c3781268662="" class="ng-tns-c3781268662-44"><code _ngcontent-ng-c3781268662="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3781268662-44 no-decoration-radius">DB_CONNECTION=mysql             # Hoặc pgsql, sqlsrv
DB_HOST=my-cloud-db-endpoint.com  # Endpoint (URL) của DB trên Cloud
DB_PORT=3306
DB_DATABASE=mydatabase_cloud
DB_USERNAME=cloud_user
DB_PASSWORD=mySecurePassword
</code></pre><!----></div></div></div><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p></p><h3>Các Tính năng Tận dụng</h3><p></p><p>Khi sử dụng Cloud Database với Laravel, bạn tận dụng được các lợi ích sau:</p><ol start="1"><li><p><b>Tính sẵn sàng và Khả năng Mở rộng (Scalability):</b> Các dịch vụ đám mây cho phép bạn dễ dàng mở rộng tài nguyên (CPU, RAM) và không gian lưu trữ mà không cần downtime, điều này rất quan trọng cho các ứng dụng Laravel có lượng truy cập cao.</p></li><li><p><b>Quản lý Tự động:</b> Nhà cung cấp đám mây lo việc sao lưu (backup), vá lỗi bảo mật (patching), và bảo trì hệ thống, giúp lập trình viên tập trung vào logic ứng dụng.</p></li><li><p><b>Hiệu suất:</b> Các dịch vụ như Amazon Aurora (tương thích MySQL/PostgreSQL) được tối ưu hóa đặc biệt cho hiệu suất cao.</p></li></ol><!--EndFragment-->
</body>
</html>

2. Kết nối project
<img width="1141" height="305" alt="Screenshot (1370)" src="https://github.com/user-attachments/assets/802c1394-05aa-467f-ae88-a0c195f418c8" />
<img width="945" height="227" alt="Screenshot (1371)" src="https://github.com/user-attachments/assets/76372da0-d0b7-4ee3-9214-d4d14ff8c51e" />
<img width="1116" height="471" alt="Screenshot (1372)" src="https://github.com/user-attachments/assets/d323d166-7cda-4500-81b0-5b749e2883ae" />

