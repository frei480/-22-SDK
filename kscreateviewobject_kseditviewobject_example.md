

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


| » Нет разделов более высокого уровня « ksCreateViewObject, ksEditViewObject - Пример использования | Scroll |
| --- | --- |
  
// создать объект в интерактивном режиме (позиционная линия выноски)

reference posLeader = ksCreateViewObject(POSLEADER_OBJ );

if (posLeader){

LightObj(posLeader, 1);

Message("Позиционная линия выноски");

LightObj(posLeader, 0);

if (ksEditViewObject(posLeader)) {

LightObj(posLeader, 1);

Message("Отредактированная позиционная линия выноски");

LightObj(posLeader, 0);

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |