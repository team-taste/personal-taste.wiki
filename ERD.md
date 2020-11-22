# ERD
![personal_taste](https://user-images.githubusercontent.com/18029569/99897627-655eb700-2cde-11eb-90f1-81a9ba9be062.png)

#### host :
#### domain : personal_taste
#### DDL

```SQL
CREATE TABLE IF NOT EXISTS `personal_taste`.`user` (
  `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(128) NOT NULL,
  `user_name` VARCHAR(128) NOT NULL,
  `password` VARCHAR(128) NOT NULL,
  `age` INT NOT NULL,
  `gender` VARCHAR(45) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `creared_by` VARCHAR(45) NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `updated_by` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB

CREATE TABLE IF NOT EXISTS `personal_taste`.`taste` (
  `id` BIGINT(20) NOT NULL,
  `taste_name` VARCHAR(128) NOT NULL,
  `priority` INT NOT NULL,
  `created_at` DATETIME NOT NULL,
  `created_by` VARCHAR(45) NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `updated_by` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB

CREATE TABLE IF NOT EXISTS `personal_taste`.`taste_option` (
  `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `taste_id` BIGINT(20) NOT NULL,
  `option_name` VARCHAR(45) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `created_by` VARCHAR(45) NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `updated_by` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB

CREATE TABLE IF NOT EXISTS `personal_taste`.`user_taste` (
  `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT(20) NOT NULL,
  `taste_option_id` BIGINT(20) NOT NULL,
  `active_yn` TINYINT(1) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `created_by` VARCHAR(45) NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `updated_by` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`)
)
ENGINE = InnoDB
```
