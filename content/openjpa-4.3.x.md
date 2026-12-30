Title: OpenJPA 4.3.X

# OpenJPA 4.3.x

The Apache OpenJPA community is currently mainly working on Apache OpenJPA 4.3.x.

This distribution implements the Jakarta Persistence API 3.2 and replaces OpenJPA 4.2.x. The Jakarta Persistence 3.2
TCK was run on PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, Oracle and Apache Derby; see the
[TCK results](tck-results-4.3.0.html).

Some changes alter the mapping or the behaviour of existing applications. Read the upgrade notes in the
[release notes](/builds/4.3.0/apache-openjpa/RELEASE-NOTES.html) and the Migration Considerations of the
[reference guide](documentation.html) before upgrading.

Additional information on the OpenJPA project may be found at [the project web site](https://openjpa.apache.org).

# Changes in OpenJPA 4.3.0

<h1>Release Notes - OpenJPA - Version 4.3.0</h1>
<h2>        Sub-task
</h2>
<ul>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3111'>OPENJPA-3111</a>] -         JPQL ON condition requires parentheses
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3112'>OPENJPA-3112</a>] -         Entity joins are not supported in JPQL and in Criteria From.join(Class)
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3113'>OPENJPA-3113</a>] -         JPQL FUNCTION() invocation is not supported
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3114'>OPENJPA-3114</a>] -         JPQL: unqualified paths and UPDATE without identification variable are not supported
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3115'>OPENJPA-3115</a>] -         JPQL CONCAT accepts at most three arguments
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3116'>OPENJPA-3116</a>] -         JPQL ESCAPE and TRIM character do not accept an input parameter
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3117'>OPENJPA-3117</a>] -         JPQL numeric literals: BI and BD suffixes are not supported, floating point literals are typed BigDecimal
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3118'>OPENJPA-3118</a>] -         JPQL ORDER BY an arithmetic or || expression that starts with a path fails to parse
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3119'>OPENJPA-3119</a>] -         JPQL ID() and VERSION() do not accept a single-valued association path
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3120'>OPENJPA-3120</a>] -         JPQL rejects KEY, ENTRY and TREAT paths in IN, IS NULL, fetch joins and subqueries
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3121'>OPENJPA-3121</a>] -         JPQL AVG and POWER return the operand type instead of Double
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3122'>OPENJPA-3122</a>] -         createEntityManager(SynchronizationType) on a resource-local factory does not throw IllegalStateException
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3123'>OPENJPA-3123</a>] -         EntityManager.refresh(Object, LockModeType, Map) modifies the caller&#x27;s properties map
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3124'>OPENJPA-3124</a>] -         Generated TABLE, SEQUENCE and UUID ids are not set when @PrePersist runs
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3125'>OPENJPA-3125</a>] -         EntityTransaction.setTimeout sets the entity manager query timeout in milliseconds
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3126'>OPENJPA-3126</a>] -         runInTransaction and callInTransaction wrap the exception thrown by the function
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3127'>OPENJPA-3127</a>] -         EntityManager.getProperties() does not throw IllegalStateException after close()
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3128'>OPENJPA-3128</a>] -         PersistenceUnitUtil getClass, isInstance, getVersion and load throw the wrong exceptions
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3129'>OPENJPA-3129</a>] -         Query lock mode outside a transaction fails at setLockMode or with the wrong exception
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3130'>OPENJPA-3130</a>] -         Query.getCacheRetrieveMode and getCacheStoreMode ignore the EntityManager mode and String hints
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3131'>OPENJPA-3131</a>] -         StoredProcedureQuery rejects schema qualified names and ignores ParameterMode
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3132'>OPENJPA-3132</a>] -         EntityManagerFactory.getNamedQueries(Object.class) skips queries without a result class
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3133'>OPENJPA-3133</a>] -         EntityGraph.addTreatedSubgraph returns a subgraph that is not part of the graph
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3134'>OPENJPA-3134</a>] -         @NamedEntityGraph ignores includeAllAttributes, subclassSubgraphs and nested subgraphs
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3135'>OPENJPA-3135</a>] -         Graph.addSubgraph(String) on a collection uses the collection type
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3136'>OPENJPA-3136</a>] -         Named entity graphs can be modified through getEntityGraph and createEntityGraph
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3137'>OPENJPA-3137</a>] -         orm.xml converter, convert and map-key-convert elements are ignored
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3138'>OPENJPA-3138</a>] -         named-entity-graph in orm.xml is ignored
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3139'>OPENJPA-3139</a>] -         orm.xml index and foreign-key elements fail with ClassCastException and NullPointerException
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3140'>OPENJPA-3140</a>] -         orm.xml sequence-generator without sequence-name fails with NullPointerException
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3141'>OPENJPA-3141</a>] -         Schema generation database action &quot;validate&quot; is rejected
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3142'>OPENJPA-3142</a>] -         persistence.xml extension elements of another namespace are read as standard elements
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3143'>OPENJPA-3143</a>] -         PersistenceProvider.generateSchema fails for an unknown unit and creates tables when no action is set
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3144'>OPENJPA-3144</a>] -         SchemaManager.truncate() does not re-import the data of the load script
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3145'>OPENJPA-3145</a>] -         check and comment members of @Table and @Column are ignored in schema generation
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3146'>OPENJPA-3146</a>] -         options member is ignored on annotations other than @Table and @Column
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3147'>OPENJPA-3147</a>] -         foreignKey is ignored on several annotations and foreignKeyDefinition is never used
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3148'>OPENJPA-3148</a>] -         indexes member is ignored on @SecondaryTable, @CollectionTable and @TableGenerator
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3149'>OPENJPA-3149</a>] -         Generator name defaulting and package-level generators are not supported
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3150'>OPENJPA-3150</a>] -         @EntityResult lockMode and @ColumnResult type are ignored for scalar columns
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3151'>OPENJPA-3151</a>] -         @Convert(disableConversion=true) does not disable an auto-apply converter
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3152'>OPENJPA-3152</a>] -         Auto-apply converters are applied to @Enumerated, @Temporal and embedded id attributes
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3153'>OPENJPA-3153</a>] -         Auto-apply converters are not applied to primitive attributes, element collections and map keys or values
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3154'>OPENJPA-3154</a>] -         @Convert(attributeName=&quot;key&quot;) on a map with a basic key type is ignored
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3155'>OPENJPA-3155</a>] -         Generated metamodel has no String constants for attribute names
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3156'>OPENJPA-3156</a>] -         Generated metamodel misses GRAPH_ constants, TypedQueryReference and EntityGraph fields
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3157'>OPENJPA-3157</a>] -         Generated QUERY_ and MAPPING_ constant names have no underscore at camel case boundaries
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3158'>OPENJPA-3158</a>] -         Criteria Order.reverse() changes the Order instead of returning a new one
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3159'>OPENJPA-3159</a>] -         CriteriaQuery, CriteriaUpdate and CriteriaDelete are not Serializable
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3160'>OPENJPA-3160</a>] -         CriteriaBuilder.extract rejects LocalDateTimeField.DATE and TIME
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3161'>OPENJPA-3161</a>] -         CriteriaBuilder.treat(Path, Class) throws for a path that is not a Root or Join
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3162'>OPENJPA-3162</a>] -         Criteria selectCase and coalesce builders return Object or null from getJavaType()
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3163'>OPENJPA-3163</a>] -         JPQL LEFT JOIN ON condition is applied in the WHERE clause
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3164'>OPENJPA-3164</a>] -         EntityManager.unwrap() does not throw IllegalStateException after close()
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3165'>OPENJPA-3165</a>] -         check and comment members of @JoinColumn, @JoinTable, @SecondaryTable, @CollectionTable and orm.xml are ignored in schema generation
    </li>
</ul>

<h2>        Bug
</h2>
<ul>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2485'>OPENJPA-2485</a>] -         @MapsId will replace the real column in schema
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2670'>OPENJPA-2670</a>] -         implement JPA-2.1 createEntityManager with SynchronizationType
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2729'>OPENJPA-2729</a>] -         problem with ToUpperCase and ToLowerCase
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2732'>OPENJPA-2732</a>] -         Providing extra parameters to a query results in a wrong error message
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2734'>OPENJPA-2734</a>] -         Annotation processor is not registered in openjpa-persistence
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2841'>OPENJPA-2841</a>] -         Broken superfluous joins with subqueries
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-2913'>OPENJPA-2913</a>] -         TableJDBCSeq can generate duplicate IDs if allocate() is called
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3090'>OPENJPA-3090</a>] -         EntityManagerFactory.callInTransaction() throws for any non-entity result, after the transaction has committed
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3091'>OPENJPA-3091</a>] -         JPQL set operations (UNION/INTERSECT/EXCEPT) lose their projection: typed queries fail, results come back as Object[], and re-running a query returns wrong results
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3092'>OPENJPA-3092</a>] -         Criteria API set operations lose the projection of their first operand
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3093'>OPENJPA-3093</a>] -         Removing an entity loads its lazy to-one relations
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3096'>OPENJPA-3096</a>] -         TCPRemoteCommitProvider doesn&#x27;t set local address while creating sending socket
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3097'>OPENJPA-3097</a>] -         Runtime enhancement of already loaded entity classes fails with &#x27;attempted to change superclass or interfaces&#x27; since 4.2.0
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3098'>OPENJPA-3098</a>] -         MySQL and MariaDB: bulk DELETE whose WHERE clause uses a relation also deletes the rows of the joined table
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3099'>OPENJPA-3099</a>] -         TYPE() of a single-valued path is not joined: bulk DELETE deletes all rows, SELECT fails
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3100'>OPENJPA-3100</a>] -         Stored procedure changes are not committed by EntityTransaction.commit() in an optimistic transaction
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3102'>OPENJPA-3102</a>] -         Use the BeanManager passed in jakarta.persistence.bean.manager for CDI entity listeners
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3103'>OPENJPA-3103</a>] -         Fully qualified enum literal whose package starts like an identifier is parsed as a path (&quot;non-entity variable&quot;)
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3104'>OPENJPA-3104</a>] -         Spurious UPDATE of an unchanged unenhanced instance on flush after a bulk DELETE removed its row
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3106'>OPENJPA-3106</a>] -         Non-deterministic AttributeConverter makes an unchanged field dirty on every flush
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3107'>OPENJPA-3107</a>] -         Static metamodel generated by AnnotationProcessor6 in 4.2.0 is rejected at runtime: &quot;class_&quot; field has less than two type parameters
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3108'>OPENJPA-3108</a>] -         Query cache keeps a result older than a committed transaction: endStoreManagerTransaction evicts before the JDBC commit and never after
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3109'>OPENJPA-3109</a>] -         jakarta.persistence.loadgraph and jakarta.persistence.fetchgraph are not supported
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3168'>OPENJPA-3168</a>] -         EntityManager.getProperties() contains null values without a connection user name
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3171'>OPENJPA-3171</a>] -         Named foreign key of a secondary table is not used when a field is mapped to the table
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3173'>OPENJPA-3173</a>] -         EntityManager.getProperties() contains openjpa.jdbc.SynchronizeMappings with a null value
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3174'>OPENJPA-3174</a>] -         A @TableGenerator declared on another entity is not found
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3175'>OPENJPA-3175</a>] -         A fetch join over a map-valued collection returns the root once per element while the entities are managed
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3176'>OPENJPA-3176</a>] -         Property access: the instance variable of an unloaded lazy element collection is null
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3178'>OPENJPA-3178</a>] -         PostgreSQL bool/boolean columns reflected as Types.BOOLEAN are deemed incompatible with Java boolean mappings (Types.BIT) during schema validation
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3179'>OPENJPA-3179</a>] -         Element collection returns elements of the wrong type if another entity maps the same column with a different Java type
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3180'>OPENJPA-3180</a>] -         EntityManager.isJoinedToTransaction() returns false for an entity manager created inside a JTA transaction
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3181'>OPENJPA-3181</a>] -         createEntityManager(Map) fails with ClassCastException for the map returned by EntityManager.getProperties()
    </li>
</ul>

<h2>        Improvement
</h2>
<ul>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3088'>OPENJPA-3088</a>] -         Make the build reproducible
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3089'>OPENJPA-3089</a>] -         Add context interception on entity listeners when running in CDI environments
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3094'>OPENJPA-3094</a>] -         Bulk delete and update use a subquery for a single table on PostgreSQL and Derby
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3101'>OPENJPA-3101</a>] -         Add context interception to AttributeConverter when running in CDI environment
    </li>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3177'>OPENJPA-3177</a>] -         Code should be refactored to have one style
    </li>
</ul>

<h2>        Task
</h2>
<ul>
    <li>[<a href='https://issues.apache.org/jira/browse/OPENJPA-3095'>OPENJPA-3095</a>] -         Dependencies should be up-to-date
    </li>
</ul>
