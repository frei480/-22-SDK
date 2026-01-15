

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) CreatePartInAssembly - Получить указатель на интерфейс детали, создаваемой в сборке | Scroll [ [ [ ](ksdocument3d_defaultplacement.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_create.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH CreatePartInAssembly (BSTR fileName,

LPDISPATCH plane);

Синтаксис COM:

LPPART CreatePartInAssembly (LPOLESTR fileName,

LPENTITY plane);

Входные параметры:

| fileName | \- имя файла детали создаваемой в сборке, |
| --- | --- |
| plane | \- указатель на интерфейс плоского объекта [ksEntity](ksentity.md) или [IEntity](ksentity.md), к которому приклеивается деталь. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс детали, создаваемой в сборке [ksPart](kspart.md) или [IPart](kspart.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |