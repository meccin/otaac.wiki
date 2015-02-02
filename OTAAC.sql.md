```
--
-- Estrutura da tabela 'otaac_posts'
--

CREATE TABLE otaac_posts (
    id int unsigned not null auto_increment primary key,
    title varchar(80) not null,
    body text not null,
    situation char(1) not null default 'A' comment 'A = Active, I = Inactive',
    created datetime,
    created_by int not null,
    modified datetime,
    modified_by int
);

-- --------------------------------------------------------

--
-- Estrutura da tabela 'otaac_translations' NOT used
--

CREATE TABLE otaac_translations (
    id int unsigned not null auto_increment primary key,
    en_us varchar(255) not null,
    pt_br varchar(255) not null,
);

-- --------------------------------------------------------
```