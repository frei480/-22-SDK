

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Условное изображение резьбы (Интерфейсы ksThreadDefinition, IThreadDefinition) ](ksthreaddefinition.md) > [IThreadDefinition - свойства ](ksthreaddefinition_props.md) faceValue- Направление построения резьбы | Scroll [ [ [ ](ksthreaddefinition_length.md "К следующему разделу")](ksthreaddefinition_props.md "На уровень выше")](ksthreaddefinition_dr.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksthreaddefinition.md)

Тип данных: BOOL

Синтаксис Automation:

| faceValue = iThreadDefinition.faceValue | Получить свойство ([* ](1.md)) |
| --- | --- |
| iThreadDefinition.faceValue = faceValue | Установить свойство ([* ](1.md)) |
| iThreadDefinition.GetFaceValue() | Получить свойство ([**](2.md)) |
| iThreadDefinition.SetFaceValue(faceValue) | Установить свойство ([**](2.md)) |
  
Примечание:

Если базовое ребро изменено, то при вызове методов Update или Create автоматически будет произведена проверка направления резьбы. В случае ошибки направление изменится.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |