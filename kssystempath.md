

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksSystemPath - Получить системный путь установленного типа | Scroll [ [ [ ](kssystempathw.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksstopprogressbar.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssystempath_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksSystemPath](kompasobject_kssystempath.md).

Синтаксис:

int ksSystemPath (char *buff, int bufLen, int pathType);

[Типы системных путей...](foldertypes.md)

Входные параметры:

| bufLen | \- длина отведенного буфера для строки пути в символах, |
| --- | --- |
| pathType | \- тип системной папки. |
  
Выходные параметры:

| *buff | \- строка полного пути (включая завершающий 0). |
| --- | --- |
  
Возвращаемое значение:

|  | длина строки полного пути. |
| --- | --- |
  
Примечание:

1\. Строка пути не должна завершаться символом '\' (за исключением случая корневой папки устройства - "<drive>:\").

2\. При использовании Unicode следует использовать функцию [ksSystemPathW](kssystempathw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |