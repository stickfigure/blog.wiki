# July 12, 2011

<p><p><i>This is part 2 in a series about the architecture of <a href="http://www.similarity.com/">Similarity.com</a>.  For a general overview, see [[How To Build An Online Dating Site, Part 1]].</i></p>

<p>Like a lot of people building websites today, I emerged from the 2000s with a lot of experience building applications using the "traditional web stack":  Some sort of web server that accepts HTTP requests, issues SQL queries to an RDBMS, and returns the results as formatted HTML.  Starting in university and proceeding throughout my career, I learned the "correct" way to model data structures and query them with relational algebra.</p>

<p>Ten years ago, if you asked me to model an online dating site with people, answers to questions, freeform essays, etc, I would have built an attractive, normalized structure like this:</p>

```sql
CREATE TABLE person (
   id INT PRIMARY KEY,
   name VARCHAR(255),
   email VARCHAR(255),
   first_login TIMESTAMP,
   last_login TIMESTAMP,
   birth DATE,
   sex CHAR(1),
   orientation CHAR(1));
```
```sql
CREATE TABLE like (
   id INT PRIMARY KEY,
   person_id INT,
   like_id INT,
   value INT);
```
```sql
CREATE TABLE essay_question (
   id INT PRIMARY KEY,
   question VARCHAR(255));
```
```sql
CREATE TABLE essay_answer (
   id INT PRIMARY KEY,
   person_id INT,
   question_id INT,
   answer VARCHAR(4096));
```
<p>In fact, back in 2001 I built <a href="http://web.archive.org/web/20010723023420/http://www.similarity.com/">and launched</a> an early version of Similarity that had a structure almost exactly like this.  It worked just fine... for all 75 people that ever logged into the site.</p>

<p>In retrospect, if I ever had real traffic, this schema would not have performed.  It requires 3-4 queries just to fetch a single profile.  Rendering 50 match results might have required hundreds of queries.  Enough caching, database replication, and clever query optimization might have made this work at scale... but I'd rather spend my time implementing new features.</p>

<p>This is, I think, what is driving the development of NoSQL databases.  The load requirements of a modern mass-consumer web application are so severe that traditional database modeling falls apart; there's so much denormalization and hackery required that your system stops looking like an RDBMS.  In fact, if you examine how <a href="http://www.infoq.com/presentations/Infrastructure-at-Facebook">Facebook has evolved their MySQL system</a>, you will notice they've abandoned the relational pretense entirely:</p>

<ul><li>The database is a key-value store federated across thousands of instances.</li>
<li>Values are schemaless serialized blobs.</li>
<li>There are no joins, no transactions across entities.</li>
</ul><p>Lo and behold, this is almost <i>exactly</i> what NoSQL databases like MongoDB and the Google App Engine datastore are like.  The terrific flexibility of having a schemaless, blob-like data structure means you can elegantly denormalize your data into chunks that are optimal for your queries.</p>

<p>For example, when Similarity renders a set of 50 match results, it needs almost all the stored information for 51 users (the matches + you).  The optimum chunk size for this query is "all the data for a single user".</p>

![Matches Screenshot](https://raw.githubusercontent.com/wiki/stickfigure/blog/assets/How-To-Build-An-Online-Dating-Site-Part-2/matches_screenshot.jpg)

<p>The sequence diagram for every match request looks like this:</p>

![Sequence Diagram](https://raw.githubusercontent.com/wiki/stickfigure/blog/assets/How-To-Build-An-Online-Dating-Site-Part-2/match_sequence_diagram.jpg)

<p>Since the match engine simply returns IDs, the Core must fetch Person objects for each of the 50 match results from the datastore.  This is fast because the data is often retrieved from memcache and cache misses are parallelized in the datastore.</p>

<p>Thus we arrive of what the Similarity schema for a user actually looks like.  Here is an excerpt of the <em>Person</em> class.  This Java code completely defines the datastore "schema" - there is no DDL.  The annotations are from <a href="http://objectify-appengine.googlecode.com/">Objectify</a> but a nearly identical set of annotations would be appropriate for MongoDB/Morphia[1].</p>

```java
@Unindexed
@Cached
public class Person {
    @Id
    long id;
    
    String firstName;
    String name;
    String email;
    Date firstLogin;
    Date lastLogin;
    java.sql.Date birth;
    Sex sex;
    Orientation orientation;
    
    /** The things the user has liked and how much they liked it. */
    @Serialized
    @NotSaved(IfEmpty.class)
    Map<long likevalue> likes = new LinkedHashMap<long likevalue>();
    
    /** Map of question text to answer text */
    @Serialized
    @NotSaved(IfEmpty.class)
    LinkedHashMap<string string> freeForms = new LinkedHashMap<string string>();
    
    /** Ordinal index of the last change that affects the match engine. */
    @Indexed
    @NotSaved(IfNull.class)
    Long change;
}
```

<p>This heavily-denormalized approach also has performance benefits when populating the match engine.  Remember from <a href="http://blog.similarity.com/post/6630711016/how-to-build-an-online-dating-site-part-1">Part 1</a> that match instances are "slaved" to the master datastore, polling periodically for changed user records.  A single query can efficiently obtain all the information necessary:</p>

```java
Query<person> people = ofy.query(Person.class)
    .filter("change >=", startingAtChange)
    .order("change")
    .limit(maxCount);
```

<p>Even in the event of catastrophic simultaneous failure of all match nodes, a fresh node can repopulate itself from the master source at many thousands of user records per second.</p>

<h3>Conclusion</h3>

<p>On the <a href="http://groups.google.com/group/objectify-appengine">Objectify mailing list</a>, people often ask questions like "I have students and professors and exams, how should I model them?"  In a relational world, this would be a meaningful question, but it doesn't make sense in the world of NoSQL.  There is no canonical schema anymore.  Instead you should ask:  What high-volume queries will I need to serve with my data?  Then work backwards from there.</p>

<hr><p>[1] - Scott Hernandez, who maintains the <a href="http://code.google.com/p/morphia/">Morphia</a> driver for MongoDB, was an early collaborator on Objectify.  We have tried to maintain a consistent set of annotations where appropriate.</p> </table></table></p>

[original](http://blog.similarity.com/post/7541938593/how-to-build-an-online-dating-site-nosql-edition)