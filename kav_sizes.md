Модуль работы с единицами измерения.

# Класс FileDimensionSystems(Enum)
Описание: Допустимые системы именований размеров файлов

Значения:
* CI
* IEC
* JEDEC

## Метод get_default (classmethod)

Описание: 

Получение значения по-умолчанию. Выдается IEC



# Класс FileDimensionCI(Enum)
Описание: Измерение фалов в системе СИ

Значения:
* B
* kB
* MB
* GB
* TB
* PB
* EB
* ZB
* YB

## Метод get_base

Описание: Получение основания. 1000

## Метод get_default

Описание: Получение значения по-умолчанию. Выдается MB

# Класс FileDimensionIEC(Enum)
Описание: Измерение фалов в системе IEC

Значения:
* B
* KiB
* MiB
* GiB
* TiB
* PiB
* EiB
* ZiB
* YiB

## Метод get_base

Описание: Получение основания. 1024

## Метод get_default

Описание: Получение значения по-умолчанию. Выдается MiB

# Класс FileDimensionJEDEC(Enum)
Описание: Измерение фалов в системе JEDEC

Значения:
* B
* KB
* MB
* GB

## Метод get_base

Описание: Получение основания. 1024

## Метод get_default

Описание: Получение значения по-умолчанию. Выдается MB

# Класс FileSizes
Описание: Класс размеров файлов

## Метод __init__

Описание: Конструктор

Параметры: 
* @param value: Значение размера файла
* @param file_dimension: Измерение файла (type=FileDimensionCI|FileDimensionIEC|FileDimensionJEDEC)
* @param logger: logger из kav_logging

## Метод get_bytes

Описание: Преобразование размера файла в количество байт

## Метод get_from_bytes

Описание: Получение размера файла из количества байт

Параметры: 
* @param size: Размер файла в байтах
* @param file_dimension_system: Система именования размеров файлов

Результат:
* @rtype: FileSizes

## Метод get_from_str

Описание: Получение размера файла из количества байт

Параметры: 
* @param stroke: Строка с размером файла
* @param file_dimension_system: Система именования размеров файлов
* @param logger: logger из kav_logging

Результат:
* @rtype: FileSizes

## Метод get_file_dimension

Описание: Получаем класс системы именования размеров файлов


