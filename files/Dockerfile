FROM mongo:7.0
ADD ./data/mongodb/init.sh /docker-entrypoint-initdb.d/
ENTRYPOINT ["docker-entrypoint.sh"]
