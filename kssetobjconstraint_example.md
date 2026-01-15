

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


| » Нет разделов более высокого уровня « ksSetObjConstraint - пример использования | Scroll |
| --- | --- |
  
//Установить ограничение "равенство радиусов двух дуг/окружностей"

reference p;

RequestInfo info;

//обнулить структуру info;

memset(&info, 0, sizeof(info));

double x, y;

info.prompt = "Укажите первую дугу или окружность";

int j = Cursor (&info, &x ,&y, 0);

if (j) {

if (ExistObj(p = FindObj (x, y, 1e6))) {

info.prompt = "Укажите вторую дугу или окружность";

j = Cursor (&info, &x ,&y, 0);

reference p1;

if (j) {

if (ExistObj (p1 = FindObj (x, y, 1e6))) {

ConstraintParam par;

memset (&par, 0, sizeof (par));

par.constrType = CONSTRAINT_EQUAL_RADIUS;

par.partner = p1;

ksSetObjConstraint (p, &par);

}

}

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |