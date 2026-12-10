FROM ghcr.io/astral-sh/uv:python3.13-alpine

ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Install system dependencies
RUN apk update \
    && apk add postgresql-dev gcc python3-dev musl-dev coreutils

WORKDIR /

# Copy dependency files
COPY pyproject.toml uv.lock ./

# Install Python dependencies with uv
RUN uv export --frozen --no-dev --no-emit-project -o requirements.lock.txt \
 && uv pip install --system --no-cache -r requirements.lock.txt

# copy app
COPY sessionnet /scraper/sessionnet
COPY scrapy.cfg /scraper

# install cron file
COPY crontab crontab.tmp
RUN chmod 0644 crontab.tmp \
    && crontab crontab.tmp \
    && rm -rf crontab.tmp

WORKDIR /scraper
ENTRYPOINT ["scrapy"]
