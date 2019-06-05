Differences between nosql and sql:

1. SQL databases are relational and use tables whereas noSQL is non-relational and does not use tables.
2. noSQL databases do not have defined schemas whereas SQL databases do.
3. noSQL are good for hierarchical data storage whereas SQL databases are not.

Here are the differences in how SQL and noSQL databases look by comparing Mongo and postgreSQL schemas:

```
// require mongoose
const mongoose = require('mongoose');

// Connect to mongoose
mongoose.connect(process.env.MONGODB_URI);

const db = mongoose.connection;
mongoose.promise = global.promise;

// Error handling for mongoose db
db.on('error', err => {
  console.error('connection error:', err);
});

// Instantiate schema
const Schema = mongoose.Schema;

// create schema
const jobListing = new Schema(
  {
    id: String,
    company: { type: String, trim: true },
    experience: String,
    role: String,
    description: { type: String, trim: true },
    title: { type: String, trim: true },
    location: { type: String, trim: true },
    skills: [String],
    url: String,
  },
  {
    timestamps: true,
  }
);

// Index important fields in the jobListing schema with search weights
// for more accurate results
jobListing.index(
  {
    company: 'text',
    role: 'text',
    experience: 'text',
    description: 'text',
    title: 'text',
    location: 'text',
  },
  {
    weights: {
      company: 3,
      role: 3,
      experience: 3,
      description: 1,
      title: 3,
      location: 3,
    },
  }
);

const JobListing = mongoose.model('JobListing', jobListing);

module.exports = JobListing;

```

```
// Drop tables
DROP TABLE IF EXISTS weathers;
DROP TABLE IF EXISTS events;
DROP TABLE IF EXISTS movies;
DROP TABLE IF EXISTS yelps;
DROP TABLE IF EXISTS locations;

// Create a table locations
CREATE TABLE locations (
  id SERIAL PRIMARY KEY,
  search_query VARCHAR(100),
  formatted_query VARCHAR(100),
  latitude NUMERIC(10, 7),
  longitude NUMERIC(10, 7)
);

// Create table weathers
CREATE TABLE weathers (
  id SERIAL PRIMARY KEY,
  forecast VARCHAR(500),
  time VARCHAR(100),
  created_at BIGINT,
  location_id INTEGER NOT NULL,
  FOREIGN KEY (location_id) REFERENCES locations (id)
);
```