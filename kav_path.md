Модуль работы с путями.

# Класс KavPath
## Метод is_network_directory (static)

Описание: 

Определение, является ли путь сетевой папкой

Параметры: 
* :param directory_path: Путь к каталогу

Результат:
* :return: bool

## Метод list_files

Описание: Получение списка имен файлов в каталоге с требуемым расширением. Выводятся только имена файлов с расширениями без путей к файлам.

Параметры: 
* @param directory: Путь к каталогу
* @param patterns: Шаблоны
* @param logger: logger из kav_logging
* @param case_sensitive: Регистрозависимость
   
Результат:
* @rtype: list
