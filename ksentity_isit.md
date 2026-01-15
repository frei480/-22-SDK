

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [ksEntity - методы ](ksentity_methods.md) IsIt - Проверить объект на соответствие указанному типу | Scroll [ [ [ ](ksentity_setadvancedcolor.md "К следующему разделу")](ksentity_methods.md "На уровень выше")](ksentity_iscreated.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentity.md)

Синтаксис Automation:

BOOL IsIt (short objType);

Синтаксис COM:

BOOL IsIt (short objType)

Входной параметр:

| objType | \- тип объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- если тип объекта указан правильно. |
| --- | --- |
  
[Типы объектов...](obj3dtype.md)

Примечание:

Числовой идентификатор типа объекта не должен превышать идентификатора объекта, всегда последнего из Entity.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |