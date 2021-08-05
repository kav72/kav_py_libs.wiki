Модуль протоколирования. Является надстройкой над logging.handlers.RotatingFileHandler

# Класс KavLog
## Метод get_logger (static)

Описание: 

Инициализация логгера с применением Formatter. Настройка вывода в файл и на экран

Параметры: 
* :param **filename**: Путь к log-файлу
* :param **log_level**: Уровень детализации протокола. CRITICAL/ERROR/WARNING/INFO/DEBUG/NOTSET
* :param **file_size**: Размер log-файла в системе IEC
* :param **backup_count**: Количество файлов предыдущих протоколов

Результат:
* :return: logging.Logger либо None

## Метод get_log_filename (static)

Описание: 

Определение полного имени файла протоколирования для Windows и Linux.
* Для Windows - в Appdata\Roaming\<app_name>
* Для Linux - если есть каталог в ~/.config/<app_name>, то в нем. Если нет, то в /var/log/<app_name>

Параметры: 
* :param app_name: Имя приложения
* :param force_filename: Принудительное полное имя файла настроек

Результат:
* :return: Полное имя файла настроек