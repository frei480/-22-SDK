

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarkNodes ](imarknodes.md) > [IMarkNodes - методы ](imarknodes_methods.md) Add - Создать узел (добавить узел в коллекцию) | Scroll [ [ [ ](imarknodes_clear.md "К следующему разделу")](imarknodes_methods.md "На уровень выше")](imarknodes_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarknodes.md)

Синтаксис Automation:

LPDISPATH Add( ksMarkNodeEnum Type,

VARIANT Index );

Синтаксис COM:

HRESULT Add( ksMarkNodeEnum Type,

VARIANT Index, IMarkNode** Result);

Входные параметры:

| Type | \- тип марки из перечисления [ksMarkNodeEnum,](ksmarknodeenum.md) |
| --- | --- |
| Index | \- индекс узла для вставки марки. Поддерживаются следующие типы: VT_I4 - добавление узла по индексу, -1 - добавление в конец списка, VT_BSTR - добавление узла перед элементом с заданным именем, VT_DISPATCH - добавление узла перед заданным. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс узла [IMarkNode](imarknode.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать дополнительные узлы для марок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |