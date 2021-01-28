# 1 MyBatis映射器

## 创建AyUserDao.xml文件
命名惯例：文件名称和AyUserDao接口保持一致  
Mapper文件的模版如下：
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ay.dao.AyUserDao">
    <!-- 在这里添加映射元素 -->
</mapper>
```
## 1.1 映射器的主要元素
* `select` 配置查询语句映射  
* `insert` 配置插入语句映射  
* `delete` 配置删除语句映射  
* `update` 配置更新语句映射  
* `sql` 可以定义可重用的sql语句块  
* `resultMap` 配置Java返回值和数据库返回值的映射  
* `cache` 配置给定命名空间的缓存  
* `cache-ref` 引用其他命名空间的缓存  

```
package com.ay.dao;

import com.ay.model.AyUser;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface AyUserDao {
    List<AyUser> findAll();

    AyUser findById(Integer id);

    List<AyUser> findByName(String name);

    int countByName(String name);

    int insert(AyUser ayUser);

    int delete(int id);

    int update(AyUser ayUser);
}
```

## 1.2 select元素
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ay.dao.AyUserDao">

    <sql id="userField">
        ${prefix}.id, ${prefix}.name, ${prefix}.password
    </sql>
    <insert id="insert" useGeneratedKeys="true" keyProperty="id">
        <selectKey keyProperty="id" keyColumn="id" resultType="int" order="BEFORE">
            select max(id) + 2 as id from ay_user;
        </selectKey>
        insert into ay_user(id, name, password) value(#{id}, #{name}, #{password});
    </insert>

    <delete id="delete" parameterType="int">
        delete from ay_user where id = #{id};
    </delete>

    <update id="update">
        update ay_user set name = #{name}, password = #{password} where id = #{id};
    </update>

    <resultMap id="userMap" type="com.ay.model.AyUser">
        <id property="id" column="id"/>
        <result property="name" column="name"/>
        <result property="password" column="passwordPlus"/>
    </resultMap>

    <select id="findAll" resultMap="userMap">
        select *
        from ay_user a;
    </select>

    <select id="findById" parameterType="integer" resultType="com.ay.model.AyUser">
        select * from ay_user where id = ${id};
    </select>

    <select id="findByName" parameterType="string" resultType="com.ay.model.AyUser">
        select * from ay_user where name = #{name};
    </select>

    <select id="countByName" parameterType="string" resultType="java.lang.Integer">
        select count(*) from ay_user where name = #{name};
    </select>
</mapper>
```
