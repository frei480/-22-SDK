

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


| » Нет разделов более высокого уровня « GetViewReference пример использования | Scroll |
| --- | --- |
  
//получим указатель на первый вид

reference v = GetViewReference (1);

if (v)

{

ViewParam par;

//возьмем параметры вида

if (GetObjParam (v, &par, sizeof (ViewParam), ALLPARAM))

{

char buf[255];

sprintf (buf,

"Параметры вида\nx = %0.1f, y = %0.1f\nscale=

%0.1f ang =%0.1f state=%d\nname=%s",

par.x, par.y, par.scale, par.ang, par.state, par.name);

Message(buf);

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |