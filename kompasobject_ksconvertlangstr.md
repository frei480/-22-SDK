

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksConvertLangStr - Конвертировать строку src в dst в соответствии с текущим словарем | Scroll [ [ [ ](kompasobject_ksconvertlangstrex.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksconvertlangmenu.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании экспортных функций [ksConvertLangStr](ksconvertlangstr.md).

Синтаксис Automation:

BSTR ksConvertLangStr (BSTR src);

Входной параметр:

| src | \- исходная строка. |
| --- | --- |
  
Возвращаемое значение:

|  | \- переведенная строка. |
| --- | --- |
  
Примечание.

Словарь сохраняется в файле с расширением dic. Строки файла должны иметь следующий формат:

"Вращение"="Rotation"

"Параметры"="Parameters"

...

...

"Перемещение"="Moving"

Строки файла должны быть отсортированы по алфавиту.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |