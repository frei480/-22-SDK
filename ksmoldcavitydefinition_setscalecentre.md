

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Интерфейс операции вычитания компонентов (ksMoldCavityDefinition, IMoldCavityDefinition) ](ksmoldcavitydefinition.md) > [ksMoldCavityDefinition - методы ](ksmoldcavitydefinition_methods.md) SetScaleCentre - Установить вершину, относительно которой выполняется масштабирование | Scroll [ [ [ ](ksmacro3ddefinition.md "К следующему разделу")](ksmoldcavitydefinition_methods.md "На уровень выше")](ksmoldcavitydefinition_partarray.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmoldcavitydefinition.md)

Синтаксис Automation:

VARIANT_BOOL SetScaleCentre( LPDISPATCH vert );

Синтаксис COM:

BOOL SetScaleCentre( LPENTITY vert );

Входные параметры:

| vert | \- Указатель на интерфейс коллекции компонентов [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи |
  
Примечания.

В качестве вершины могут использоваться характерные точки графических объектов в эскизах (например, конец отрезка, центр окружности и т.п.) или начала координат. Если вершина не указана, то используется точка, являющаяся центром масс деталей.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |