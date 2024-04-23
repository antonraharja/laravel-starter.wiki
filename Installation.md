# Installation

1. Get from github
   ```
   git clone https://github.com/antonraharja/laravel-starter starter`
   ```

2. Enter installation path and edit `.env`
   
   In `.env` you need to edit at least `APP_NAME` `APP_URL` and `DB_*`
   ```
   cd starter
   cp .env.example .env
   nano .env
   ```

3. Important, one-time during first installation only, create table **registries**
   
   Change **DBUser** and **DBName** below according to your database setup
   ```
   mysql -uDBUser -p DBName < database/init.sql
   ```
   
4. Install composer packages
   ```
   composer install
   ```

5. Generate key
   ```
   php artisan key:generate
   ```

6. Install database tables with some starter contents and setup admin's password
   ```
   php artisan migrate --seed
   ```

7. Depend on your installation you may need this
   ```
   sudo find storage/ bootstrap/ -type f -exec chmod 666 {} \;
   sudo find storage/ bootstrap/ -type d -exec chmod 777 {} \;
   ```
