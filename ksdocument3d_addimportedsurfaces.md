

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) AddImportedSurfaces - Добавить импортированные поверхности | Scroll [ [ [ ](ksdocument3d_addmateconstraint.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_additionformatparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

AddImportedSurfaces (BSTR fileName, BOOL together)

Синтаксис COM:

LPENTITYCOLLECTION AddImportedSurfaces (LPOLESTR fileName, BOOL together)

Входные параметры:

| fileName | \- имя файла (*.igs, *.sat) импортированной поверхности, |
| --- | --- |
| together | \- Если параметр имеет значение TRUE, то импортированные поверхности будут сшиваться; \- если параметр имеет значение FALSE, то будет импортирован массив импортированных поверхностей. |
  
Возвращаемое значение:

| Указатель на интерфейс [ksEntityCollection](ksentitycollection.md) или [IEntityCollection](ksentitycollection.md), | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечания:

В документ можно вставить импортированную поверхность из файла, причем в общем случае может импортироваться массив импортированных поверхностей, если together = FALSE.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |