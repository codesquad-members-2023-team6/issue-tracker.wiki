## 기술 스택

- Oracle Open JDK 11
- SpringBoot 2.7.11
- AWS EC2
- AWS RDS (mysql)
- AWS S3

## 구현 사항

### DB 모델링

<details>
<summary>

### Schema

</summary>

```sql
SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`member`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`member` (
  `member_idx` INT NOT NULL,
  `id` VARCHAR(32) NOT NULL,
  `password` VARCHAR(24) NOT NULL,
  `profile_image` VARCHAR(200) NULL DEFAULT NULL,
  `github_join` TINYINT NOT NULL,
  PRIMARY KEY (`member_idx`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE)
ENGINE = InnoDB;

-- -----------------------------------------------------
-- Table `mydb`.`label`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`label` (
  `label_idx` INT NOT NULL,
  `label_title` VARCHAR(1000) NOT NULL,
  `label_discription` VARCHAR(1000) NULL DEFAULT NULL,
  `label_background_color` VARCHAR(40) NOT NULL,
  `label_text_color` TINYINT NOT NULL,
  `label_deleted` TINYINT NOT NULL,
  PRIMARY KEY (`label_idx`))
ENGINE = InnoDB;

-- -----------------------------------------------------
-- Table `mydb`.`milestone`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`milestone` (
  `milestone_idx` INT NOT NULL,
  `milestone_title` VARCHAR(1000) NOT NULL,
  `milestone_status` TINYINT NOT NULL,
  `milestone_ended_at` DATETIME NULL DEFAULT NULL,
  `milestone_contents` VARCHAR(1000) NULL DEFAULT NULL,
  `milestone_deleted` TINYINT NOT NULL,
  PRIMARY KEY (`milestone_idx`))
ENGINE = InnoDB;

-- -----------------------------------------------------
-- Table `mydb`.`issue`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`issue` (
  `issue_idx` INT NOT NULL,
  `issue_title` VARCHAR(100) NOT NULL,
  `issue_contents` VARCHAR(6000) NOT NULL,
  `issue_status` TINYINT NOT NULL,
  `issue_created_at` DATETIME NOT NULL,
  `issue_edited_at` DATETIME NULL DEFAULT NULL,
  `issue_label_idx` INT NULL DEFAULT NULL,
  `issue_deleted` TINYINT NOT NULL,
  `member_idx_writer` INT NOT NULL,
  `member_idx_assignnee` INT NULL,
  `milestone_idx` INT NOT NULL,
  PRIMARY KEY (`issue_idx`),
  INDEX `fk_issue_member_idx` (`member_idx_assignnee` ASC) VISIBLE,
  INDEX `fk_issue_milestone1_idx` (`milestone_idx` ASC) VISIBLE,
  INDEX `fk_issue_member1_idx` (`member_idx_writer` ASC) VISIBLE,
  CONSTRAINT `fk_issue_member`
    FOREIGN KEY (`member_idx_assignnee`)
    REFERENCES `mydb`.`member` (`member_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_milestone1`
    FOREIGN KEY (`milestone_idx`)
    REFERENCES `mydb`.`milestone` (`milestone_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_member1`
    FOREIGN KEY (`member_idx_writer`)
    REFERENCES `mydb`.`member` (`member_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

-- -----------------------------------------------------
-- Table `mydb`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`comment` (
  `comment_idx` INT NOT NULL,
  `issue_idx` INT NULL DEFAULT NULL,
  `comment_contents` VARCHAR(1000) NOT NULL,
  `comment_created_at` DATETIME NOT NULL,
  `comment_edited_at` DATETIME NULL DEFAULT NULL,
  `comment_deleted` TINYINT NULL DEFAULT NULL,
  `member_idx` INT NOT NULL,
  `issue_issue_idx` INT NOT NULL,
  INDEX `fk_comment_member1_idx` (`member_idx` ASC) VISIBLE,
  INDEX `fk_comment_issue1_idx` (`issue_issue_idx` ASC) VISIBLE,
  PRIMARY KEY (`comment_idx`),
  CONSTRAINT `fk_comment_member1`
    FOREIGN KEY (`member_idx`)
    REFERENCES `mydb`.`member` (`member_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_issue1`
    FOREIGN KEY (`issue_issue_idx`)
    REFERENCES `mydb`.`issue` (`issue_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

-- -----------------------------------------------------
-- Table `mydb`.`issue_has_label`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`issue_has_label` (
  `issue_idx` INT NOT NULL,
  `label_idx` INT NOT NULL,
  PRIMARY KEY (`issue_idx`, `label_idx`),
  INDEX `fk_issue_has_label_label1_idx` (`label_idx` ASC) VISIBLE,
  INDEX `fk_issue_has_label_issue1_idx` (`issue_idx` ASC) VISIBLE,
  CONSTRAINT `fk_issue_has_label_issue1`
    FOREIGN KEY (`issue_idx`)
    REFERENCES `mydb`.`issue` (`issue_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_has_label_label1`
    FOREIGN KEY (`label_idx`)
    REFERENCES `mydb`.`label` (`label_idx`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

</details>

### ERD

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/14e8cfda-eadf-4de3-9143-ea32b224ec12/Untitled.png)

### API 명세서

- [[초안 링크](https://www.notion.so/API-acebddfaf1ab4f80af3d7c7fa0a60a7a)](https://www.notion.so/API-acebddfaf1ab4f80af3d7c7fa0a60a7a)

### 인프라 설계

![image](https://github.com/codesquad-members-2023-team6/issue-tracker/assets/103120173/108f4e89-ba36-47d8-9e02-aa4ecf2f4615)


- [[1차~2차 설계 참고 링크](https://www.notion.so/ad6fdf0fd1c841209dfc23c8aa85edfe)](https://www.notion.so/ad6fdf0fd1c841209dfc23c8aa85edfe)

### AWS ResourceMap

![image](https://github.com/codesquad-members-2023-team6/issue-tracker/assets/103120173/777d9b74-e1e1-44ea-880a-86ccb9833389)


---
# Trouble shooting
## 트러블 슈팅 notion
- [링크](https://codesquad-team6.notion.site/4e7a4a7f8a3b4acb8af49ec0bdc0cf84?v=1731fbf6e38e46bd855a8d468849e0d0)