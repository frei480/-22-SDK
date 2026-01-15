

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) Интерфейс управления положением компонентов в сборке (Интерфейсы ksComponentPositioner, IComponentPositioner) | Scroll [ [ [ ](kscomponentpositioner_methods.md "К следующему разделу")](ksdocument3d.md "На уровень выше")](ispecification3d_spcincludepart.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс управления положением компонентов в сборке.

| ksComponentPositioner | \- интерфейс Automation |
| --- | --- |
| IComponentPositioner | \- интерфейс COM |
  
Описание:

Сдвиг проводится в плоскости, которая определена относительно сборки. Для сдвига точка захвата должна быть определена в системе координат сдвигаемого компонента, а точка сдвига должна быть в системе координат сборки и преобразована в проекцию на плоскость сдвига. Перед началом сдвига нужно задать плоскость и точку захвата.

Вращение проводится относительно оси, которая задается относительно сборки. Перед началом вращения нужно задать ось вращения. Это может быть ось или прямолинейное ребро. Начало перемещения определяется вызовом метода [Prepare](kscomponentpositioner_prepare.md). Окончание перемещения определяется вызовом метода [Finish](kscomponentpositioner_finish.md). Между ними может быть сколько угодно вызовов [MoveComponent](kscomponentpositioner_movecomponent.md) или [RotateComponent](kscomponentpositioner_rotatecomponent.md) в зависимости от указанного [типа перемещения](positioner_type.md).

Примечание:

Данный интерфейс может быть получен с использованием метода интерфейса [ksDocument3D::ComponentPositioner](ksdocument3d_componentpositioner.md).

Подразделы:

[IComponentPositioner - методы ](kscomponentpositioner_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |