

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Условное изображение резьбы (Интерфейсы ksThreadDefinition, IThreadDefinition) ](ksthreaddefinition.md) > [IThreadDefinition - методы ](ksthreaddefinition_methods.md) GetBaseObject - Получить указатель на интерфейс базового объекта (ребра или грани), по которому строится резьба | Scroll [ [ [ ](ksthreaddefinition_getfacebegin.md "К следующему разделу")](ksthreaddefinition_methods.md "На уровень выше")](ksthreaddefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksthreaddefinition.md)

Синтаксис Automation:

LPDISPATCH GetBaseObject();

Синтаксис COM:

LPENTITY GetBaseObject();

Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Примечание:

1\. Базовый объект может быть как ребром, так и гранью. Тип базового объекта определяется методами интерфейсов [ksEntity](ksentity.md) или [IEntity](ksentity.md).

2\. Если базовым объектом является ребро, то базовая грань определяется автоматически. При этом задание начальной и конечной грани не обязательно, хотя возможно. Если базовым объектом является грань, то указывать начальную и конечную грани необходимо. Базовая грань должна быть цилиндрической либо конической, начальная и конечная грань - любые грани, ограничивающие резьбу. Базовое ребро должно быть окружностью, принадлежащей цилиндру.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |