# 🏠 Home Service System

A comprehensive PHP-based home service booking platform that connects service providers with customers. Built with pure PHP, MySQL, Bootstrap, and jQuery.

![PHP](https://img.shields.io/badge/PHP-7%2B-blue)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-orange)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.x-purple)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Login Credentials](#login-credentials)
- [Usage Guide](#usage-guide)
- [Screenshots](#screenshots)
- [Security Notes](#security-notes)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### For Customers
- 🔍 **Search Professionals** - Find plumbers, electricians, mobile repairers, etc. by city
- 📱 **Easy Booking** - Book services with simple form submission
- 👤 **Customer Account** - Create and manage customer profile
- 📊 **Booking History** - View all past and current bookings
- 💬 **Service Queries** - Add special requests/notes for service providers

### For Service Providers
- 📝 **Provider Registration** - Register as a service provider
- ⚙️ **Manage Profile** - Update services, contact info, and photos
- 🔐 **Secure Login** - Provider-specific authentication
- 📋 **Booking Management** - View and manage incoming service requests
- 🏙️ **City-Based Listing** - Listed in customer searches by city

### For Admin
- 👥 **Provider Management** - View, edit, and delete service providers
- 📅 **Booking Management** - Monitor and manage all bookings
- 🔐 **Admin Dashboard** - Complete control panel
- 📊 **System Overview** - View system statistics

---

## 💻 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | PHP 7+ (No frameworks) |
| **Database** | MySQL 5.7+ |
| **Frontend** | HTML5, Bootstrap 4 |
| **UI Framework** | Bootstrap Bootswatch Theme |
| **JavaScript** | jQuery |
| **Architecture** | MVC-like pattern |

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **PHP 7.0+** with PDO MySQL extension
- **MySQL 5.7+** or **MariaDB 10.5+**
- **Composer** (optional, for dependency management)
- **Web Server** (Apache, Nginx, or PHP built-in server)
- **Git** (for cloning the repository)

### Recommended System Requirements
- RAM: 512 MB minimum
- Disk Space: 100 MB
- OS: Windows, macOS, or Linux

---

## 🚀 Installation

### Option 1: Using Git
```bash
# Clone the repository
git clone https://github.com/yourusername/home-service-system.git
cd homeservices

# No composer dependencies needed - pure PHP
```

### Option 2: Manual Download
1. Download the ZIP file from GitHub
2. Extract to your web server directory
3. Navigate to the project folder

---

## ⚙️ Configuration

### Step 1: Configure Database Connection

Edit [scripts/DB.php](scripts/DB.php) with your database credentials:

```php
private const HOST = "your_host";
private const DBNAME = "your_database";
private const USERNAME = "your_username";
private const PASSWORD = "your_password";
```

### Supported Database Options:

#### Option A: Local MySQL/MariaDB
```php
private const HOST = "localhost";
private const DBNAME = "services";
private const USERNAME = "root";
private const PASSWORD = "";
```

#### Option B: DB4Free (Cloud - Recommended)
```php
private const HOST = "db4free.net";
private const DBNAME = "your_db_name";
private const USERNAME = "your_db_user";
private const PASSWORD = "your_db_password";
```

**Get DB4Free credentials:**
1. Visit [db4free.net](https://www.db4free.net/)
2. Sign up and create a new database
3. Note your credentials
4. Update [scripts/DB.php](scripts/DB.php)

---

## 🗄️ Database Setup

### Step 1: Create Database

```bash
# Using MySQL command line
mysql -u root -p
CREATE DATABASE services;
EXIT;
```

### Step 2: Import Schema

```bash
# Option A: Using MySQL CLI
mysql -u root -p services < main.sql

# Option B: Using phpMyAdmin
# 1. Open phpMyAdmin
# 2. Create database 'services'
# 3. Go to Import tab
# 4. Upload main.sql file
# 5. Click Import
```

### Database Structure

**providers** - Service provider profiles
```sql
- id (Primary Key)
- name
- contact
- profession
- city
- password (hashed)
- descr, adder1, adder2, photo
```

**bookings** - Service requests
```sql
- id (Primary Key)
- provider_id (Foreign Key)
- fname, lname, contact
- adder, date, payment
- queries (special requests)
```

**customers** - Customer profiles
```sql
- id (Primary Key)
- name, email (Unique), password (hashed)
```

---

## 🏃 Running the Application

### Method 1: PHP Built-in Server (Recommended for Development)

```bash
# Navigate to project directory
cd homeservices

# Start development server
php -S localhost:8000

# Access the application
# Browser: http://localhost:8000
```

### Method 2: Apache with Virtual Host

1. Place `homeservices` in Apache `htdocs` folder
2. Configure virtual host in `httpd-vhosts.conf`:
```apache
<VirtualHost *:80>
    ServerName homeservices.local
    DocumentRoot "C:/xampp/htdocs/homeservices"
    <Directory "C:/xampp/htdocs/homeservices">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
3. Add to `hosts` file: `127.0.0.1 homeservices.local`
4. Access: `http://homeservices.local`

### Method 3: XAMPP/WAMP
1. Copy `homeservices` to `htdocs` (XAMPP) or `www` (WAMP)
2. Start Apache and MySQL
3. Access: `http://localhost/homeservices`

---

## 📁 Project Structure

```
homeservices/
├── index.php                    # Landing page
├── login.php                    # Admin/Provider login
├── register.php                 # Provider registration
├── booking.php                  # Booking management
├── admin.php                    # Admin dashboard
├── provider.php                 # Provider dashboard
├── about.php                    # About page
├── main.sql                     # Database schema
├── README.md                    # Project documentation
│
├── scripts/
│   ├── DB.php                   # Database connection (PDO)
│   ├── session.php              # Session management
│   ├── checklogin.php           # Login validation
│   ├── login.php                # Login processing
│   ├── register.php             # Registration processing
│   ├── customer_login.php       # Customer authentication
│   ├── customer_register.php    # Customer signup
│   ├── customer_dashboard.php   # Customer panel
│   ├── searchproviders.php      # Provider search logic
│   ├── bookhall.php             # Booking processing
│   ├── updatehall.php           # Profile update
│   ├── helpers.php              # Utility functions
│   └── test.php                 # Testing utilities
│
├── include/
│   ├── header.php               # Header template
│   └── footer.php               # Footer template
│
├── css/
│   └── bootstrap.min.css        # Bootstrap framework
│
├── js/
│   └── jquery.js                # jQuery library
│
├── images/
│   └── s.html                   # Sample images
│
└── msg/
    ├── admin.php                # Admin messages
    ├── booking.php              # Booking messages
    ├── login.php                # Login messages
    ├── register.php             # Registration messages
    └── managehall.php           # Management messages
```

---

## 🔑 Login Credentials

### Admin Account (Pre-configured)
```
Mobile Number: 7070808080
Password: admin123
```

### Test Provider Account (Create via Registration)
- Use the registration form at `/register.php`
- Set your profession, city, and contact info

### Test Customer Account (Create via Registration)
- Use the customer registration form at `/register.php`
- Set your email and password

---

## 📖 Usage Guide

### For Customers

1. **Search Professionals**
   - Visit homepage
   - Select city and profession
   - Browse available providers
   - Click "Book" to request service

2. **Complete Booking**
   - Fill booking details (date, time, address)
   - Add special requests
   - Select payment method
   - Submit booking

3. **Track Bookings**
   - Login to customer dashboard
   - View booking status
   - Modify or cancel bookings

### For Service Providers

1. **Register**
   - Go to `/register.php`
   - Enter professional details
   - Create secure password
   - Set city and specialty

2. **Manage Profile**
   - Update services and rates
   - Add professional photo
   - Edit contact information
   - Change password

3. **View Bookings**
   - Login to provider dashboard
   - See incoming service requests
   - Accept or decline bookings
   - Manage schedule

### For Admin

1. **Access Admin Panel**
   - Login at `/admin.php` with admin credentials
   - View complete dashboard

2. **Manage Providers**
   - View all registered providers
   - Edit provider details
   - Remove providers if needed

3. **Manage Bookings**
   - Monitor all bookings
   - View booking details
   - Resolve disputes

---

## 🖼️ Key Pages

| Page | URL | Purpose |
|------|-----|---------|
| Landing | `/index.php` | Homepage with city/profession search |
| Login | `/login.php` | Admin/Provider login |
| Register | `/register.php` | Provider registration |
| Booking | `/booking.php` | Manage bookings |
| Admin | `/admin.php` | Admin dashboard |
| Provider | `/provider.php` | Provider dashboard |
| About | `/about.php` | About page |

---

## ⚠️ Security Notes

### ⚠️ Important: This project is for LEARNING PURPOSES ONLY

**Security Issues in Current Version:**
- ❌ Passwords stored in **plain text** (should use `password_hash()`)
- ❌ No input validation/sanitization (SQL injection risk)
- ❌ No CSRF token protection
- ❌ No rate limiting on login attempts
- ❌ No encrypted connections
- ❌ Session hijacking possible

### For Production Use:

```php
// ✅ Hash passwords
$hashed_password = password_hash($password, PASSWORD_BCRYPT);

// ✅ Validate and sanitize inputs
$email = filter_var($_POST['email'], FILTER_VALIDATE_EMAIL);
$name = htmlspecialchars($_POST['name'], ENT_QUOTES, 'UTF-8');

// ✅ Use prepared statements (already using PDO)
$stmt = $pdo->prepare("SELECT * FROM providers WHERE contact = ?");
$stmt->execute([$contact]);

// ✅ Add CSRF tokens to forms
// ✅ Use HTTPS/SSL
// ✅ Implement rate limiting
// ✅ Add input validation on all fields
```

### Recommendations:
1. Never use this in production without security improvements
2. Use a PHP framework (Laravel, Symfony) for production
3. Implement proper password hashing
4. Add API authentication if building mobile apps
5. Use environment variables for sensitive data
6. Implement proper error logging
7. Add CAPTCHA for registration

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** changes (`git commit -m 'Add amazing feature'`)
4. **Push** to branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Guidelines:
- Follow PSR-12 coding standard
- Add comments for complex logic
- Test thoroughly before submitting
- Update documentation as needed

---

## 🐛 Troubleshooting

### Issue: Database Connection Error
```
Solution: Check DB.php credentials match your database
```

### Issue: 404 Errors on Pages
```
Solution: Ensure PHP is serving from correct directory
Use: php -S localhost:8000
```

### Issue: Login Not Working
```
Solution: Check session.php is included in header.php
Verify $_SESSION variables are being set correctly
```

### Issue: Bookings Not Saving
```
Solution: Check database tables exist
Verify SQL schema imported successfully
```

---

## 📚 Additional Resources

- [PHP Documentation](https://www.php.net/docs.php)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Bootstrap Documentation](https://getbootstrap.com/docs)
- [jQuery Documentation](https://jquery.com/)
- [DB4Free Guide](https://www.db4free.net/faq.php)

---

## 📝 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

You can fully copy or redistribute any part including assets, **no license or credit required**.

---

## 👨‍💻 Author

Created as a learning project to understand:
- PHP core concepts without frameworks
- MySQL database design
- User authentication and authorization
- MVC architecture patterns
- Bootstrap UI framework

---

## 📮 Support

For issues, questions, or suggestions:
- Open an Issue on GitHub
- Submit a Pull Request
- Contact: [your-email@example.com](mailto:your-email@example.com)

---

## 🎯 Future Enhancements

- [ ] Payment gateway integration (Stripe, PayPal)
- [ ] Email notifications for bookings
- [ ] SMS alerts for customers
- [ ] Rating and review system
- [ ] Service provider verification
- [ ] Advanced booking calendar
- [ ] Mobile app version
- [ ] Real-time chat support
- [ ] Analytics dashboard
- [ ] Multi-language support

---

## 📊 Database Relationships

```
┌─────────────┐
│  Providers  │ (1)
└──────┬──────┘
       │
       │ (1 to Many)
       │
       ▼
┌─────────────┐
│  Bookings   │ (Many)
└─────────────┘

Customers can view Bookings
Providers can view Bookings
Admin can manage both
```

---

**Happy Coding! 🚀**

*Last Updated: June 2026*
