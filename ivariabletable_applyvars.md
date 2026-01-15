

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariableTable ](ivariabletable.md) > [IVariableTable - методы ](ivariabletable_methods.md) ApplyVars - Применить параметры строки к компоненту | Scroll [ [ [ ](ivariabletable_clear.md "К следующему разделу")](ivariabletable_methods.md "На уровень выше")](ivariabletable_addrow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariabletable.md)

Синтаксис Automation:

BOOL ApplyVars (VARIANT index);

Синтаксис COM:

HRESULT ApplyVars (VARIANT index, VARIANT_BOOL * result);

Входные параметры:

| index | \- индекс строки типа long или комментарий к строке типа BSTR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- значения параметров из заданной строки успешно применены к компоненту, |
| --- | --- |
| FALSE | \- значения параметров из заданной строки не применены к компоненту. |
  
Примечание:

Метод доступен только для верхнего компонента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |