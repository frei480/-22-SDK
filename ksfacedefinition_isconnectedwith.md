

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Грань (Интерфейсы ksFaceDefinition, IFaceDefinition) ](ksfacedefinition.md) > [IFaceDefinition - методы ](ksfacedefinition_methods.md) IsConnectedWith - Проверить, связаны ли грани | Scroll [ [ [ ](ksfacedefinition_iscylinder.md "К следующему разделу")](ksfacedefinition_methods.md "На уровень выше")](ksfacedefinition_iscone.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksfacedefinition.md)

Синтаксис Automation:

BOOL IsConnectedWith (LPDISPATCH other);

Синтаксис COM:

BOOL IsConnectedWith (LPFACEDEFINITION other);

Входные параметры:

|  | \- указатель на интерфейс [ksFaceDefinition](ksfacedefinition.md) или [IFaceDefinition](ksfacedefinition.md) другой грани. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- если грани связаны, |
| --- | --- |
| FALSE | \- если грани не связаны. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |