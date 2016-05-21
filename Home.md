Welcome to the php_commandline_mini_project wiki!


# Steps:

1. clone the repo to a local Dir.
2. run the following command: 
   php -r 'include "SalaryDateUtil.php";SalaryDateUtil::generate();' 
   to execute with default values.
3. to run with a diff file name and/or a diff year please run the following 
    php -r 'include "SalaryDateUtil.php";SalaryDateUtil::generate("new_file_name", year);'
    ****(year - number)
    ****both args can get null as value for default values.