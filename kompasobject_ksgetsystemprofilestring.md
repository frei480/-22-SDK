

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Сервисные функции ](ag92071.md) ksGetSystemProfileString - Получить строку из файла инициализации системы или из реестра | Scroll [ [ [ ](kompasobject_ksisenabletaskaccess.md "К следующему разделу")](ag92071.md "На уровень выше")](kompasobject_ksgetsystemversion.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)..

Аналог данного метода при использовании API экспортных функций - [ksGetSystemProfileString](ksgetsystemprofilestring.md).

Синтаксис Automation:

BSTR ksGetSystemProfileString (BSTR lpSection,

BSTR lpKey);

Входные параметры:

| lpSection | \- имя секции, |
| --- | --- |
| lpKey | \- имя ключа. |
  
Возвращаемое значение:

| строка из файла инициализации системы (kompasw.ini) или из реестра (Registry) | \- в случае успеха, |
| --- | --- |
| NULL | \- если секция или ключ не найдены. |
  
Пример:

lpSection = "Directories"

lpKey = "Sys"

Результат: lpReturnedString = "c:\Program Files\Kompas54\Sys"

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |