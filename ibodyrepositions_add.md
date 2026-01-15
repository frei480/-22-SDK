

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IBodyRepositions ](ibodyrepositions.md) > [IBodyRepositions - методы ](ibodyrepositions_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](ibodyreposition.md "К следующему разделу")](ibodyrepositions_methods.md "На уровень выше")](ibodyrepositions_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibodyrepositions.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IBodyReposition * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IBodyReposition](ibodyreposition.md). |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс операции перепозиционирования тела, поверхности.

2\. После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |