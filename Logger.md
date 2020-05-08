
logger = Logging.getLogger(__name__)

logger.basicConfig(level="INFO")

logger.info("Error:", exc_info=True)