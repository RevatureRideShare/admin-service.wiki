# What does the Admin Service consist of?

## Admin Table (In PostgreSQL database for table admin)
* admin_id primary key numeric 
* email not null unique varchar(50) 
* first_name not null varchar(50) 	 	
* last_name not null varchar(50)
* account_status boolean 

## Admin Bean
* int adminID;
* String email;
* String firstName;
* String lastName;
* boolean accountStatus;

## Admin Repo (Additional methods)
* Admin findByEmail(String email);

## Admin Service
* Admin createAdmin(Admin admin);
* void deleteAdmin(Admin admin);
* Admin updateAdmin(Admin admin);
* Optional<Admin> getAdminByID(int adminID);
* Admin getAdminByEmail(String email);
* List<Admin> getAllAdmins();

## Admin Controller
* POST ("/admin") - ResponseEntity<?> createAdmin(@RequestBody Admin admin);
* GET ("/admin") - ResponseEntity<List<Admin>> getAllAdmins();
* GET ("/admin/{email}") - ResponseEntity<?> getAdminByEmail(@PathVariable("email") String email);