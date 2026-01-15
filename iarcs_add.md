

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IArcs ](iarcs.md) > [IArcs - методы ](iarcs_methods.md) Add - Создать дугу (добавить дугу в коллекцию) | Scroll [ [ [ ](ibeziers.md "К следующему разделу")](iarcs_methods.md "На уровень выше")](iarcs_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarcs.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add([out, retval] IArc** Result);

Возвращаемое значение:

| Result | \- Указатель на базовый интерфейс для дуг [IArc](iarc.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс дуги. После получения нового интерфейса нужно задать параметры дуги и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |