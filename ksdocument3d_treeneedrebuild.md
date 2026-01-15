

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - свойства ](ksdocument3d_properties.md) treeNeedRebuild - Необходимость перестроения дерева при изменении его состава | Scroll [ [ [ ](ksdocument3d_windowneedrebuild.md "К следующему разделу")](ksdocument3d_properties.md "На уровень выше")](ksdocument3d_shadedwireframe.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- разрешить перестраивать дерево, |
| --- | --- |
| FALSE | \- запретить перестраивать дерево. |
  
Синтаксис:

| treeNeedRebuild = iDocument3D.treeNeedRebuild | Получить свойство([* ](1.md)) |
| --- | --- |
| iDocument3D.treeNeedRebuild = treeNeedRebuild | Установить свойство ([* ](1.md)) |
| treeNeedRebuild = iDocument3D.GetTreeNeedRebuild() | Получить свойство ([**](2.md)) |
| iDocument3D.SetTreeNeedRebuild (treeNeedRebuild) | Установить свойство ([**](2.md)) |
  
Примечания:

1\. Так как после вызова [ksEntity::Update](ksentity_update.md) у любого объекта модель будет перестраиваться, то для ускорения при перестроении группы объектов, кроме закрытия самого перестроения [ksPart::needRebuild](kspart_needrebuild.md), можно также закрыть отрисовку дерева, если она не нужна.

2\. При использовании данного свойства нужно запоминать его значение и после окончания работы с ним возвращать его в первоначальное состояние.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |