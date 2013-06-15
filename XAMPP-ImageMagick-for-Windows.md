1. Download XAMPP 1.8.1 - http://sourceforge.net/projects/xampp/files/XAMPP%20Windows/1.8.1/xampp-win32-1.8.1-VC9-installer.exe/download
2. Install XAMPP. C:/xampp/ is preferred/default
3. XAMPP Control Panel should run automatically. Install services for PHP and Apache.
3. Download ImageMagick 6.8.5-10-Q16-x86 (NOT 64bit!!!) - http://www.imagemagick.org/download/binaries/ImageMagick-6.8.5-10-Q16-x86-dll.exe
4. Install ImageMagick. Anywhere should be fine. I have mine in C:/xampp/ImageMagick.
5. Run CMD, type 'convert'. A bunch of text should display. If only one line displays, ImageMagick did not add itself to your path properly.
6. Download the imagick DLL - http://valokuva.org/~mikko/imagick-php54-php53.tgz
7. Unzip, untar. Grab php_imagick_ts.dll out of php54 directory, place it in {xampp}/php/ext/
8. Add 'extension=php_imagick_ts.dll' to {xampp}/php/php.ini . Anywhere is fine, I put it with the rest of the extension definitions
9. In XAMPP Control Panel, start Apache. Click Logs > php_error_log. If no errors, go to localhost/xampp/phpinfo.php. Ctrl+f "imagick". If found, success. If not, complain to Reilly.