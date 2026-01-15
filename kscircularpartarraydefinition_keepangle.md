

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по концентрической сетке (Интерфейсы ksCircularPartArrayDefinition, ICircularPartArrayDefinition) ](kscircularpartarraydefinition.md) > [ksCircularPartArrayDefinition - свойства ](kscircularpartarraydefinition_props.md) keepAngle - Признак сохранения угла копий | Scroll [ [ [ ](kscircularpartarraydefinition_step1.md "К следующему разделу")](kscircularpartarraydefinition_props.md "На уровень выше")](kscircularpartarraydefinition_inverce.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscircularpartarraydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- обратное направление, |
| --- | --- |
| FALSE | \- прямое направление. |
  
Синтаксис Automation:

| keepAngle = iCircularPartArray.keepAngle | Получить свойство([* ](1.md)) |
| --- | --- |
| iCircularPartArray.keepAngle = keepAngle | Установить свойство ([* ](1.md)) |
| keepAngle = iCircularPartArray.GetKeepAngle() | Получить свойство ([**](2.md)) |
| iCircularPartArray.SetKeepAngle( keepAngle ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если значение свойства равно TRUE, то необходимо сохранять угол копий.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |