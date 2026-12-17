FROM python:3.11.4-slim-buster
WORKDIR /DockerCICDPipleline
COPY . /DockerCICDPipleline
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 80
ENV NAME=World
CMD ["python", "Python.py"]
