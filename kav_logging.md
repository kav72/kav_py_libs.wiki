Модуль протоколирования. Является надстройкой над logging.handlers.RotatingFileHandler

# Класс KavLog
## Метод get_logger

Описание: Инициализация логгера с применением Formatter. Настройка вывода в файл и на экран

Параметры: 
* @param **filename**: Путь к log-файлу
* @param **log_level**: Уровень детализации протокола. CRITICAL/ERROR/WARNING/INFO/DEBUG/NOTSET
* @param **file_size**: Размер log-файла в системе IEC
* @param **backup_count**: Количество файлов предыдущих протоколов

Результат:
* @rtype: logging.Logger