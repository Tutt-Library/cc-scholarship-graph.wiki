General directions for deploying [Colorado College Scholarship Database][CC_SCHOLARS] application on
Colorado College's current VMWare environment. 

## Quick Directions
1.  Log into Virtual Machine hosting the application with a login that is in the *docker* group.
1.  Change to the `cd /opt/cc-scholarship-graph` directory and pull in the latest changes ,
    `git pull origin master`. 
1.  Rebuild the **tuttlibrary/scholarship-graph** image with the latest changes:
    `docker build --no-cache -t tuttlibrary/scholarship-graph .`
1.  Change directories to `cd /opt/production-services` that also runs CC's [Digital Repository](https://digitalccbeta.coloradocollege.edu/) Docker Compose environment for Tutt Library.
    The **production-services** is the cloned repository hosted at [https://github.com/Tutt-Library/production-services.git](https://github.com/Tutt-Library/production-services.git).
1.  Pull the latest changes using git: `git pull origin master`
1.  Stop all running images `docker-compose stop`
1.  Bring up all running containers using the newly built **tutt-library/scholarship-graph** image with `docker-compose up -d`.
1.  If data has changed, go to the next section.

## Manual Flush and Reload Knowledge Graph
1.  First delete existing data (example code from running in the Python env, see [[installing|Installing-from-source]])

<pre>
>>> import requests
>>> TRIPLESTORE_URL = "{vm-addr}:9999/blazegraph/sparql"
>>> requests.delete(TRIPLESTORE_URL)
</pre>

1. Load RDF turtle files from [Tiger Catalog](https://github.com/Tutt-Library/tiger-catalog) 

<pre>
>>> for path in ["{path-to-tiger-catalog-repo}/KnowledgeGraph/colorado-college.ttl",
                 "{path-to-tiger-catalog-repo}/KnowledgeGraph/cc-people.ttl",
                 "{path-to-tiger-catalog-repo}/KnowledgeGraph/cc-2016-2017.ttl",
                 "{path-to-tiger-catalog-repo}/KnowledgeGraph/cc-2017-2018.ttl",
                 "{path-to-tiger-catalog-repo}/KnowledgeGraph/cc-2018-2019.ttl"]:
        with open(path, 'rb') as fo:
            result = requests.post(TRIPLESTORE_URL, 
                                   data=fo.read(), 
                                   headers={"Content-Type": "text/turtle"})
            print(result.status_code)

</pre>

1. Load RDF turtle files from [Scholarship Graph](https://github.com/Tutt-Library/cc-scholarship-graph.git)
    
<pre>
>>> for path in ["{path-to-cc-scholarship-repo}/data/cc-research-statements.ttl",
                 "{path-to-cc-scholarship-repo}/data/creative-works.ttl",
                 "{path-to-cc-scholarship-repo}/data/cc-fast-subjects.ttl"]:
        with open(path, 'rb') as fo:
            result = requests.post(TRIPLESTORE_URL, 
                                   data=fo.read(), 
                                   headers={"Content-Type": "text/turtle"})
            print(result.status_code)
</pre>    
