Script for create table in MySQL

CREATE TABLE `adf_solr`.`articles` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `Title` VARCHAR(45) NULL,
  `Author` VARCHAR(45) NULL,
  `Content` VARCHAR(5000) NULL,
  PRIMARY KEY (`id`));
