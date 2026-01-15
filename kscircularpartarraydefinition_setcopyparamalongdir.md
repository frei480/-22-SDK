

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования компонентов сборки ](nt_copy_asm.md) > [Копия компонентов сборки по концентрической сетке (Интерфейсы ksCircularPartArrayDefinition, ICircularPartArrayDefinition) ](kscircularpartarraydefinition.md) > [ksCircularPartArrayDefinition - методы ](kscircularpartarraydefinition_methods.md) SetCopyParamAlongDir - Установить параметры копирования | Scroll [ [ [ ](kscurvepartarraydefinition.md "К следующему разделу")](kscircularpartarraydefinition_methods.md "На уровень выше")](kscircularpartarraydefinition_setaxis.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscircularpartarraydefinition.md)

Синтаксис Automation:

BOOL SetCopyParamAlongDir (long count,

double step,

BOOL factor,

BOOL dir);

Синтаксис COM:

BOOL SetCopyParamAlongDir (long count,

double step,

BOOL factor,

BOOL dir)

Входные параметры:

| count | \- количество копий, |
| --- | --- |
| step | \- шаг, |
| factor | \- признак полного шага, |
| dir | \- направление. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |